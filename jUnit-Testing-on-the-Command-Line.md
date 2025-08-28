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
You will have to edit the resources files that correspond to config.xml to conform to your
paths. They are in test/integration/java/resources/config*.xml and test/unit/java/resources/config*.xml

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