First run:
```sh
ant compile.test
```
Then, to run a single test class (replace com.articulate.sigma.UnitTestSuite with the test of your choice)
```sh
java -Xmx10g -Xss1m \
-cp $SIGMA_CP:$SIGMA_SRC/build/test/classes \
org.junit.runner.JUnitCore \
com.articulate.sigma.UnitTestSuite
```

one test method at a time can be run with help from the SingleJUnitTestRunner class,
for example

```sh
java -Xmx10g -Xss1m \
-cp $SIGMA_CP:$SIGMA_SRC/build/test/classes \
com.articulate.sigma.SingleJUnitTestRunner \
com.articulate.sigma.KbIntegrationTest#testIsChildOf3
```
You will have to edit the resource files test/unit/java/resources/config*.xml to conform to your
paths.

An alternative, and possibly easier way for command line invocation of unit
tests are to run these Ant tasks:

```sh
ant test.unit
ant test.integration
```

To run both of these in sequence with a single command
```sh
ant test
```

# If a test fails in github
1) Check the logs by clicking on the Actions tab, then find the workflow for Java CI with ANT that precedes the failing test report in question.

<img width="3363" height="350" alt="image" src="https://github.com/user-attachments/assets/ed5e6579-5a17-459f-aa4d-9690136d44d8" />


2) Click on build & test

<img width="3774" height="400" alt="image" src="https://github.com/user-attachments/assets/960520b3-eb10-4538-b3c7-4c678bf14d21" />


3) Click on download archive

<img width="3777" height="400" alt="image" src="https://github.com/user-attachments/assets/6d8cf798-345f-4a6d-8ab3-5bde87e51bcd" />


4) Unzip the archive and open the text file 1_Build & Test

<img width="2673" height="532" alt="image" src="https://github.com/user-attachments/assets/8024fa43-9170-4cc3-a1af-ca19ca2fefec" />