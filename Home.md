Welcome to the go-brainfuck wiki!

Idea to create an assembly language for BF

`++++++++++[>+++++++>++++++++++>+++>+<<<<-]>++.>+.+++++++..+++.>++.<<+++++++++++++++.>.+++.------.--------.>+.>.` 

// Hello
set_registers([
    (1, 'H'),
    (2, 'e'),
    (3, ' '),
    (4, '!'),
], 0)
print_register(1)
print_register(2)
set_register(2,'l')
print_register(2)
print_register(2)
set_register(2,'o')
print_register(2)

// space
print_register(3)

// World
set_register(1,'W')
print_register(1)
print_register(2)
set_register(2,'r')
print_register(2)
set_register(2,'l')
print_register(2)
set_register(2,'d')
print_register(2)
set_register(3,'!')
print_register(3)
print_register(4)

`++++++++++[>+++++++>++++++++++>+++>+<<<<-]>++.>+.+++++++..+++.>++.<<+++++++++++++++.>.+++.------.--------.>+.>.` 