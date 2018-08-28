```python
from math import log10

def print_magic_numbers(range_=None):

    if range_ is None:
        raise ValueError("'range_' cannot be None")

    magic_numbers = list()

    for number in range(range_[0], range_[1]):
        if number and calculate_digital_root(number) == 1:
            magic_numbers.append(number)
    return magic_numbers if magic_numbers else None

def calculate_digital_root(number):

    if number is None:
        raise ValueError("'number' cannot be None")
    
    if not isinstance(number, int):
        raise TypeError("'number' should be of {}".format(int))

    digits = int(log10(number)) + 1
    digital_root = 0

    while digits > 1:   
        digital_root = 0
        while number:
            digital_root = digital_root + (number % 10)
            number = number//10
        number = digital_root
        digits = int(log10(number)) + 1

    return digital_root

def main():

    print("Magic Numbers between {} are {}".format([0, 10], print_magic_numbers([0, 10])))
    print("Magic Numbers between {} are {}".format([0, 100], print_magic_numbers([0, 100])))

if __name__ == '__main__':
    main()
```