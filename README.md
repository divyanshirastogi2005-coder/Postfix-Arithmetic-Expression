# Postfix-Arithmetic-Expression
Implement a standard Stack using Python's native list structure to evaluate a valid Postfix Arithmetic Expression. Trace it with the expression "3 5 3 - *" (equivalent to $3 \times (5 - 3)$).
def evaluate_postfix(expression):
    stack = []
    tokens = expression.split()
    
    for token in tokens:
        if token.isdigit():  # If operand, push to stack
            stack.append(int(token))
        else:  # If operator, pop two elements and apply operation
            operand2 = stack.pop()
            operand1 = stack.pop()
            
            if token == '+': stack.append(operand1 + operand2)
            elif token == '-': stack.append(operand1 - operand2)
            elif token == '*': stack.append(operand1 * operand2)
            elif token == '/': stack.append(operand1 / operand2)
            
    return stack.pop()

# Test evaluation
expr = "3 5 3 - *"
result = evaluate_postfix(expr)
print(f"The postfix evaluation result of '{expr}' is: {result}")
