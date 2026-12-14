# When should automated workers clear a terrain feature?

This is a follow-up proposal to [Unciv PR #16249](https://github.com/yairm210/Unciv/pull/16249). That patch covers the fallout cases reproduced on farms and resource mines. The changes below have not been implemented.

For an improved tile, let a legal removal action compete with other jobs if **the existing improvement survives and clearing the feature alone has a positive net value**. This would also cover modded features that reduce yields without using `NullifyYields`.

## 1. Keep useful removal actions in the running

[WorkerAutomation.chooseImprovement()](https://github.com/yairm210/Unciv/blob/b6bda552184c5a0b1d68723ab3f3fa6155d74c4a/core/src/com/unciv/logic/automation/unit/WorkerAutomation.kt#L425-L512) already ranks buildable actions. Some branches can still discard a positively ranked removal when preserving an improvement or when no resource improvement is available. The fallback added in #16249 checks the top terrain for `NullifyYields`.

I'd generalize that fallback as follows.

1. Look up the removal action for the top terrain feature in `potentialTileImprovements`. This respects the unit, technology and tile restrictions, the player's vegetation setting and the list of ignored actions. Exclude actions that remove roads or improvements.
2. Simulate the removal on a copy of the tile. Check the resulting feature list, improvement, per-turn yields and resource supply for the same civilization, city and technologies. Do not include the value of building something else later.
3. If the action would destroy the existing improvement, it cannot qualify for this fallback. When replacement is disabled, a positive score should never override that restriction.
4. Use this result when preserving improvements and in the luxury or strategic resource branches where the required improvement is already present or no suitable one is available. Keep the existing priorities for other jobs.

For example, suppose a modded feature reduces a farm's food yield from 3 to 2. Clearing the feature leaves the farm intact and restores 1 Food, worth 1.2 points even with replacement disabled.

## 2. Score the change in resource supply

**Net value of clearing = weighted change in per-turn yields + adjustment for the change in resource supply**

Use `Automation.rankStatsValue()` for the yield difference. With the existing weights, gaining 1 Food and losing 1 Production gives `1 × 1.2 − 1 × 1 = +0.2`. All else being equal, the action would remain a candidate.

[The resource adjustment](https://github.com/yairm210/Unciv/blob/b6bda552184c5a0b1d68723ab3f3fa6155d74c4a/core/src/com/unciv/logic/automation/unit/WorkerAutomation.kt#L557-L612) checks whether the old improvement and the proposed action improve the resource. A Mine improves Gems. A removal action does not, even when the Mine survives. The score can therefore lose 2 points although the tile still supplies Gems.

For feature removal, compare whether the tile supplies the resource to the civ before and after the action. Keep the existing weight for luxury and strategic resources.

| Before | After | Adjustment |
| --- | --- | ---: |
| Supplied | Supplied | 0 |
| No supply | No supply | 0 |
| No supply | Supplied | +2 |
| Supplied | No supply | −2 |

For example, clearing a feature on a Gems mine increases Production from 2 to 3 while the tile continues to supply Gems. The existing calculation can give `+1 − 2 = −1`, so the worker never starts. The proposed calculation gives `+1 + 0 = +1`. This adjustment would replace the existing resource adjustment for the action to avoid counting it twice. The ±2 weight does not apply to bonus resources.

## 3. Implementation and scope

- **Reuse the tile simulation.** [TileView.getStatDiffForAlternative()](https://github.com/yairm210/Unciv/blob/b6bda552184c5a0b1d68723ab3f3fa6155d74c4a/core/src/com/unciv/view/TileView.kt#L256-L277) simulates `setImprovement = removal` but only returns the yield difference. Extracting the step that creates the resulting tile would let us read its yields, improvement and `providesResources(civ)` together. Calling only `removeTerrainFeature` would miss [removal of dependent improvements](https://github.com/yairm210/Unciv/blob/b6bda552184c5a0b1d68723ab3f3fa6155d74c4a/core/src/com/unciv/logic/map/tile/TileImprovementFunctions.kt#L383-L408).
- **Use the same calculation when selecting and starting work.** After `chooseImprovement()` selects an action, [the worker evaluates it again](https://github.com/yairm210/Unciv/blob/b6bda552184c5a0b1d68723ab3f3fa6155d74c4a/core/src/com/unciv/logic/automation/unit/WorkerAutomation.kt#L360-L417). Both steps should use the same value for clearing alone. A positive score keeps the action in consideration. Roads, repairs and other tiles may still take priority.
- **Limit the scope to clearing while retaining an improvement.** Keep the existing logic for clearing unimproved tiles before building, clearing to connect a resource, replacing improvements and planning roads. Reserving Marsh for a future Polder before Guilds is a separate planning question.

## 4. Proposed tests

For positive cases, remove competing jobs, check which action the worker selects and actually starts, then advance turns and verify the final tile.

| Scenario | Expected outcome |
| --- | --- |
| Replacement disabled, farm with a feature that only reduces Food | Clear the feature, retain the farm and restore Food. |
| Gems mine, ordinary feature whose removal restores 3 Production | Select and start clearing even if there is no new resource improvement to build. |
| Gems mine, removal already selected but worth only 1 Production | The resource adjustment is 0. The action scores +1, the worker starts and Gems remain connected after completion. |
| Dutch Polder on a Grassland Marsh | Draining would remove the Polder and reduce Food from 4 to 2. Keep the Marsh and Polder. |
| Inactive conditional penalty or nonpositive net gain | Do not clear for yield alone. |
| Worker lacks the removal ability or technology, or vegetation removal is disabled for that feature | Do not start. A worker unable to build mines may still perform a legal removal. |
| Standard fallout, planned roads, repairs and normal resource development | Keep existing fallout tests passing and preserve priorities for other jobs. |

The 11 fallout cases could share one test class, with separate test names and shared setup, teardown and completion checks. New tests should distinguish a positive action discarded during selection from a selected action that the worker never starts.
