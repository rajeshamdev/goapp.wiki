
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

