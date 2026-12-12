# ElvUI HoldToCastFix

## [v1.9.3](https://github.com/danielbehrens/ElvUI-HoldToCastFix/tree/v1.9.3) (2026-12-12)
[Full Changelog](https://github.com/danielbehrens/ElvUI-HoldToCastFix/commits/v1.9.3) [Previous Releases](https://github.com/danielbehrens/ElvUI-HoldToCastFix/releases)

- fix: bar 1 keybinds in a form or stance (Druid forms, Warrior stances, Rogue stealth) could cast the spell from the normal bar instead of the form's bar. The addon now puts Blizzard's bar 1 buttons on the same page ElvUI is showing, including when the form changes in combat ([#1](https://github.com/danielbehrens/ElvUI-HoldToCastFix/issues/1))
- fix: bar 1 keybinds are no longer re-applied while in a vehicle when ElvUI rebuilds its bindings
- change: bar 1 paging conditions are evaluated in the same order ElvUI uses, so manual bar switching takes priority over class paging as it does in ElvUI

## [v1.7.0](https://github.com/danielbehrens/ElvUI-HoldToCastFix/tree/v1.7.0) (2026-03-23)
[Full Changelog](https://github.com/danielbehrens/ElvUI-HoldToCastFix/commits/v1.7.0) [Previous Releases](https://github.com/danielbehrens/ElvUI-HoldToCastFix/releases)

- fix: bar 1 modifier-based paging (`[mod:shift]`, `[mod:ctrl]`, etc.) now fires the correct paged spell instead of always firing the unpaged bar 1 action
- note: hold-to-cast is temporarily paused while a modifier key pages bar 1 to a different bar (engine limitation); resumes when the modifier is released

## [v1.6.0](https://github.com/danielbehrens/ElvUI-HoldToCastFix/tree/v1.6.0) (2026-03-23)
[Full Changelog](https://github.com/danielbehrens/ElvUI-HoldToCastFix/commits/v1.6.0) [Previous Releases](https://github.com/danielbehrens/ElvUI-HoldToCastFix/releases)

- fix: automatically disables hold-to-cast bindings on housing plots so housing editor keybinds (1-4) work correctly; re-enables when leaving the plot

## [v1.5.3](https://github.com/danielbehrens/ElvUI-HoldToCastFix/tree/v1.5.3) (2026-03-14)
[Full Changelog](https://github.com/danielbehrens/ElvUI-HoldToCastFix/commits/v1.5.3) [Previous Releases](https://github.com/danielbehrens/ElvUI-HoldToCastFix/releases)

- - fix: resolved ADDON\_ACTION\_BLOCKED error (StanceButton1:SetShown) introduced in v1.5.2  
    - fix: Druid keybindings no longer break when shifting into Bear Form or other forms  
    - fix: improved reliability of keybinding restoration after entering dungeons while flying  
