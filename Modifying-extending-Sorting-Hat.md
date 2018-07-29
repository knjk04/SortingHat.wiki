* Add/alter your own questions and/or answers in [questions.txt](https://github.com/knjk04/SortingHat/blob/master/app/src/main/res/raw/questions.txt)

Format:
```
Line 1: [question]
Line 2: [answer 1]
Line 3: [answer 2]
Line 4: [answer 3]
Line 5: [answer 4]
Line 6: [house that corresponds to answer 1 (note: case insensitive)]
Line 7: [house that corresponds to answer 2 (note: case insensitive)]
Line 8: [house that corresponds to answer 3 (note: case insensitive)]
Line 9: [house that corresponds to answer 4 (note: case insensitive)]
```
Please follow this pattern for subsequent questions.

* Change the number of questions to match the number of questions you want to ask in QuizActivity.java
``` java
private final int NUM_QUESTIONS_TO_ASK = 15;
```

Notes:

* There has to be 4 options currently. Hopefully, this will be changed to be flexible.
  * This may mean that the format may change. If it does, this section will be updated accordingly
* Line breaks are not permitted since it will be mistaken for something else (e.g. answer 1 if on the second line)
* Questions and answers (houses, too, but they’re short, anyway) can only be on one line. If you have a a very long question and decide to break it up over more than one line, the second line will be regarded as answer 1 and the third as answer 2 and so on



