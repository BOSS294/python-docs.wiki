def find_mode_simple(data):
    if not data:  
        return None  

    counts = {}  # Dictionary to store counts
    max_count = 0 
    mode = None

    for num in data:
        # Increment the count for the current number
        counts[num] = counts.get(num, 0) + 1  
        
        # Update mode and max_count if necessary
        if counts[num] > max_count or (counts[num] == max_count and num < mode):
            max_count = counts[num]
            mode = num

    return mode

# Example usage
numbers = [6, 3, 9, 3, 6, 6, 5, 9, 3]
mode = find_mode_simple(numbers)
print(f"The mode is: {mode}") 
