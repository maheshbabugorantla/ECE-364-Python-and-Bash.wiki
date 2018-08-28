```python
from math import log10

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
    
    print(calculate_digital_root(10))   # 1
    print(calculate_digital_root(2357)) # 8
    print(calculate_digital_root(45769486)) # 4
    print(calculate_digital_root(89149))    # 4
    print(calculate_digital_root(123))    # 6
    print(calculate_digital_root(93))   # 3
    print(calculate_digital_root(33572))    # 2
    print(calculate_digital_root(99))   # 9

if __name__ == '__main__':
    main()
```