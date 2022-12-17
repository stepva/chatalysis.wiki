# Goals and plan for the hackathon

## 1. Solve distribution
* merge [#46](https://github.com/stepva/chatalysis/pull/46)
  * some issues occured - postponed to later
* discuss website design
  * discuessed - will create a Figma soon

## 2. Minor refactor
* change `None | Type` to `Optional[Type]`
* unify `SourceType` a `source.__name__`
* solve duplicate code in `_process_messages`
* create UI abstract class and make CLI inherit from this class or remove CLI altogether
* revise attribute and method visibility in classes
* template refactor

## 3. GUI redesign
* change tk widgets to `ttk`
* decide on a ttk theme to use 
* remove hardcoded values

## 4. New sources
* start with WhatsApp