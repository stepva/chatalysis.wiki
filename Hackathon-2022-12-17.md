## Goals and plan for the hackathon

* Solve distribution
  * merge [#46](https://github.com/stepva/chatalysis/pull/46)
  * create distribution packages for different OSs
  * update README
  * discuss website design
* Minor refactor
  * change `None | Type` to `Optional[Type]`
  * unify `SourceType` a `source.__name__`
  * solve duplicate code in `_process_messages`
  * create UI abstract class and make CLI inherit from this class
  * revise attribute and method visibility in classes
