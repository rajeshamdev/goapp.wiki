
# List

List is an ordered sequence of heterogeneous elements. In other words, a list can hold elements with different data types.

    example_list = [3.14159, 'apple', 23]  # Create a list of elements
    empty_list = []  # Create an empty list
    sequence_list = list(range(10))  # Create a list of first 10 whole numbers

So lists can hold integers, strings, characters, functions, and pretty much any other data type including other lists simultaneously! 

    a_list = [2, 'Github Wiki', 'A']
    
    def foo():
        print('Hello from foo()!')

    another_list = [a_list, 'Python', foo, ['yet another list']]

    print(another_list[0])  # Elements of 'aList'
    print(another_list[0][1])  # Second element of 'aList'
    print(another_list[1])  # 'Python'
    another_list[2]()  # 'Hello from foo()!'

1. append(): Use this function to add a single element to the end of a list. This function works in O(1), constant time.

1. insert(): Inserts element to the list. Use it like `list.insert(index, value)`. It works in O(n) time.

1. remove(): Removes the given element at a given index. Use it like `list.remove(element)`.

1. pop(): Removes the element at given index. If no index is given, then it removes the last element. So `list.pop()` would remove the last element.

1. reverse(): This function reverses the list. It can be used as list.reverse()

1. slicing: extract portion of list with `list[start:end]`. Here `start` and `end` indicate the starting and ending index of a list that is desired to be accessed.
    * list[start:] means all elements from and including start index
    * list[:end] means all elements until end (not including)
    * list[:] means all numbers within the range

1. stepped index: list[start:stop:step].

1. Initializing list elements: `arr[start:end] = [list, of, New, values]`.

1. Deleting elements from a list: del list[index].


