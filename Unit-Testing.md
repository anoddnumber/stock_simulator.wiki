We are using Python's built in unittest module.

Here is a useful command that finds all files starting with test in the path py/unit_tests/ and if they are children of unittest.TestCase, they will be run:

    alias test='cd /Users/samsonwong/Documents/work/workspace/stock_simulator && python -m unittest discover py/unit_tests/'