# Typesetting Problem
Our project looks into two different algorithmic approaches to solving the typesetting problem. The goal is to minimize the amount of white space when formatting a list of words into a paragraph on a page with a certain width. We compare to recursive approaches to this problem: one being a brute force approach, and the second adding memoization to store the answers to specific subproblems.

## Algorithm Performance
We ran a series of tests to analyze the performance of our baseline algorithm and optimized memoized approach. The first test we ran was a direct comparison between the two algorithms. We created a randomly generated lists of words, consisting of 2-8 characters. We varied the size of these lists, and prompted our algorithms to construct paragraphs with minimal whitespace for a page with a width of 40 characters. Including spaces, this means that 6-7 words would on average fit on one line. The sizes of our list of words varied from 5-50 words, in 5 word increments. We also set a runtime cap of 5 seconds, so that if that runtime was ever reached when testing our algorithms, that algorithm would no longer be tested.

This prompted an obstacle for us, as the baseline algorithm quickly reached this threshold. Forcing the baseline algorithm to continue to run would have been inefficient, as the runtime for testing a list of 50 characters would reach several tens of minutes for multiple trials. In reality, this would also be highly inefficient for an actual implementable algorithm. To combat the issue with having a limited sample size, we increased the repeated number of trials we tested from 3 to 10. While this increased the runtime of our testing, we believe it still took less time than asking the baseline algorithm to solve the problem for larger input sizes. 

![Benchmark Plot](assets/benchmark_plot.png)

We predicted the baseline algorithm would perform at $\mathbb{O}(2^{n-1})$ runtime, and the memoized approach would perform at $\mathbb{O}(n^2)$ runtime. Our reasoning for these predictions can be found in `planning.md`. As predicted the memoized approach performed significantly faster than the baseline algorithm  
