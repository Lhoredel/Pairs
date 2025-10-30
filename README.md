# Pairs
This code solves the Pairs problem by counting how many pairs of numbers in an array have an absolute difference equal to k. It uses a hash set for O(1) lookups to efficiently check for the existence of the complement number (current number + k) for each element. The algorithm iterates through the array once, incrementing the count whenever a valid pair is found where both numbers exist in the set.

