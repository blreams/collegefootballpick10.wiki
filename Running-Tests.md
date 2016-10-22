#### Unit Tests
Unit tests can be run pretty much anywhere. I was able to run the successfully on cygwin and linux. The procedure is fairly simple.

Run all unit tests:
* `python manage.py test pick10.tests`

Run tests from one module:
* `python manage.py test pick10.tests.test_calculator`

Run one specific test:
* `python manage.py test pick10.tests.test_calculator.CalculatorTests.test_t3_is_team1_winning_pool`

#### Functional Tests
I've only had success running functional tests on linux using phantomjs as the webdriver. Which means you must specify that as an environment variable (COLLEGEFOOTBALLPICK10_SELENIUM_WEBDRIVER = phantomjs). The actual procedure to run functional tests is remarkably similar to running unit tests.

The following tool versions seem to work for me:
  1. selenium == 2.47.0
  2. phantomjs == 2.1.1 (installed the binary directly in /usr/local/bin)

Run all functional tests:
* `python manage.py test functional_tests`

Run tests from one module:
* `python manage.py test functional_tests.test_update_games`

Run one specific test:
* `python manage.py test functional_tests.test_update_games.UpdateGamesTest.test_page_up`

#### Some hints for debugging functional tests
1. Use the python debugger.
2. You can see the html using self.browser.page_source. This is really helpful if the server throws a 404 or 500 because I turned on DEBUG so you can see all the debug info django provides.
3. You can save the html as follows:
   1. `f = open('aaa.html', 'w')`
   2. `f.write(self.browser.page_source.encode('ascii', 'ignore'))`
   3. `f.close()`
