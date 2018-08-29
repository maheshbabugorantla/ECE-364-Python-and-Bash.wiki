truncatable_prime.py
```python
from math import log10, sqrt
from sys import argv

def is_prime(number):

    number_ = int(sqrt(number))
    for divisior in range(2, number_+1):
        if not number % divisior:
            return False
    return True

def is_left_truncated_prime(number):
    
    digits = int(log10(number)) + 1
    divisor = 10**(digits - 1)

    while divisor:
        if not is_prime(number):
            return False
        number = number % divisor
        divisor = divisor//10
    return True

def is_right_truncated_prime(number):

    while number:
        if not is_prime(number):
            return False
        number = number//10
    return True

def main():

    if len(argv) < 2:
        print('Need atleast one number as a command line argument')
        print('Example\n\n\t\t\tpython truncatable_prime 1')
        print('\n\t\t\tpython truncatable_prime 3 313')
        exit(1)

    for number in map(int, argv[1:]):
        left_truncatable_, right_truncatable_ = is_left_truncated_prime(number), is_right_truncated_prime(number)
        if left_truncatable_ and right_truncatable_:
            print('{} is both left & right truncatable prime number'.format(number))
        elif left_truncatable_:
            print('{} is a left-truncated prime number'.format(number))
        elif right_truncatable_:
            print('{} is a right-truncated prime number'.format(number))
        else:
            print('{} is not left or right truncatable prime number'.format(number))

if __name__ == '__main__':
    main()
```

Run the above script as `python truncatable_prime.py 2 3 5 7 23 29 31 37 53 59 71 73 79 233 239 293 311 313 317 373 379 593 599 73939133 4 9 16 25 100`