# Ex.No.6 – AI-Assisted Programming and Debugging

## DATE: 08/12/2026

## REGISTER NO: 212225240129

## AIM

To write and implement Python code that integrates with multiple AI tools to automate API interactions, compare generated outputs, and generate actionable insights. To experiment with Persona Pattern prompting for programming applications, generate Python, C, and Java programs, identify bugs, optimize code, explain complexity, generate unit tests, and compare manual coding with AI-assisted coding.

## AI TOOLS REQUIRED

1. ChatGPT
2. Claude AI
3. Python
4. C Compiler
5. Java Compiler
6. VS Code

# EXPLANATION

AI-assisted programming uses Artificial Intelligence tools to generate, analyze, debug, and optimize computer programs.

In this experiment, ChatGPT and Claude AI are used as programming assistants to develop a Smart Parking Slot Management System.

The same programming problem is given to both AI tools. Their generated programs are compared using Python, C, and Java.

The experiment also identifies programming errors, improves code quality, analyzes time and space complexity, and generates unit test cases.

# 1. SELECTED APPLICATION

## Project Title: Smart Parking Slot Management System

### Problem Statement

In many parking areas, drivers face difficulties finding available parking spaces. Manual parking management can also lead to incorrect slot counting and inefficient vehicle management.

To solve this problem, a Smart Parking Slot Management System is developed.

The system calculates available parking spaces, monitors parking occupancy, and calculates parking fees based on the duration of parking.

### Main Objectives

1. Calculate available parking slots.
2. Monitor parking occupancy percentage.
3. Identify whether the parking area is full.
4. Calculate parking fees.
5. Validate user inputs.
6. Improve parking management efficiency.

# 2. PERSONA PATTERN PROMPT

### Definition

Persona Pattern is a prompting technique in which an AI model is assigned a specific professional role to generate responses according to that role.

### Common Prompt

"Act as an experienced software programmer. Develop a Smart Parking Slot Management System using Python, C, and Java.

The system should:

1. Accept the total number of parking slots.
2. Accept the number of occupied slots.
3. Accept the parking duration in hours.
4. Calculate available parking slots.
5. Calculate parking occupancy percentage.
6. Calculate parking fees at Rs.20 per hour.
7. Display whether parking slots are available or full.
8. Validate all inputs.

Generate clean and understandable code. Identify possible bugs, optimize the code, explain complexity, and generate unit test cases."

### Purpose

- To generate programs using different programming languages.
- To understand how AI assists programmers.
- To identify possible programming errors.
- To improve code readability and efficiency.
- To compare the outputs of different AI tools.

# 3. PYTHON CODE GENERATION USING CHATGPT

### Prompt

"Act as a Python Developer. Develop a Smart Parking Slot Management System using Python. Accept total parking slots, occupied slots, and parking duration. Calculate available slots, occupancy percentage, and parking fees at Rs.20 per hour. Include input validation and clear output."

### ChatGPT Generated Output

```python
def smart_parking(total, occupied, hours):

    rate = 20

    if total <= 0:
        return "Invalid total slots"

    if occupied < 0 or occupied > total:
        return "Invalid occupied slots"

    if hours < 0:
        return "Invalid parking hours"

    available = total - occupied

    occupancy = (occupied / total) * 100

    fee = hours * rate

    print("Available Slots:", available)
    print("Occupancy:", occupancy, "%")
    print("Parking Fee: Rs.", fee)

    if available == 0:
        print("Parking Full")
    else:
        print("Slots Available")


smart_parking(50, 35, 3)
```

### Output

```text
Available Slots: 15
Occupancy: 70.0 %
Parking Fee: Rs. 60
Slots Available
```

# 4. PYTHON CODE GENERATION USING CLAUDE AI

### Prompt

"Act as a professional Python programmer. Create a Smart Parking Management program that accepts parking capacity, occupied slots, and parking hours. Calculate available spaces, occupancy percentage, and total parking fee using Rs.20 per hour. Use reusable functions and validate incorrect inputs."

### Claude AI – Representative Code Output

```python
def calculate_parking(capacity, occupied, hours):

    if capacity <= 0:
        raise ValueError("Invalid parking capacity")

    if occupied < 0 or occupied > capacity:
        raise ValueError("Invalid occupied slots")

    if hours < 0:
        raise ValueError("Invalid parking duration")

    available = capacity - occupied

    occupancy = occupied * 100 / capacity

    parking_fee = hours * 20

    status = "Full" if available == 0 else "Available"

    return available, occupancy, parking_fee, status


try:
    result = calculate_parking(50, 35, 3)

    print("Available Slots:", result[0])
    print("Occupancy:", result[1], "%")
    print("Parking Fee: Rs.", result[2])
    print("Parking Status:", result[3])

except ValueError as error:
    print("Error:", error)
```

### Output

```text
Available Slots: 15
Occupancy: 70.0 %
Parking Fee: Rs. 60
Parking Status: Available
```

# 5. C CODE GENERATION USING CHATGPT

### Prompt

"Act as an experienced C programmer. Write a C program for a Smart Parking Slot Management System. Accept total slots, occupied slots, and parking hours. Calculate available slots, occupancy percentage, and parking fee at Rs.20 per hour. Include input validation."

### ChatGPT Generated Output

```c
#include <stdio.h>

int main() {

    int total, occupied, hours;
    int available;
    float occupancy, fee;

    printf("Enter total slots: ");
    scanf("%d", &total);

    printf("Enter occupied slots: ");
    scanf("%d", &occupied);

    printf("Enter parking hours: ");
    scanf("%d", &hours);

    if (total <= 0 || occupied < 0 ||
        occupied > total || hours < 0) {

        printf("Invalid Input");
        return 1;
    }

    available = total - occupied;

    occupancy = ((float)occupied / total) * 100;

    fee = hours * 20;

    printf("Available Slots: %d\n", available);
    printf("Occupancy: %.1f%%\n", occupancy);
    printf("Parking Fee: Rs. %.2f\n", fee);

    if (available == 0)
        printf("Parking Full");
    else
        printf("Slots Available");

    return 0;
}
```

### Output

```text
Enter total slots: 50
Enter occupied slots: 35
Enter parking hours: 3

Available Slots: 15
Occupancy: 70.0%
Parking Fee: Rs. 60.00
Slots Available
```

# 6. C CODE GENERATION USING CLAUDE AI

### Prompt

"Act as a C programming expert. Develop a Smart Parking Management program using functions. Calculate available parking slots, occupancy percentage, and parking fees. Validate total capacity, occupied slots, and parking hours. Use simple C programming concepts."

### Claude AI – Representative Code Output

```c
#include <stdio.h>

void parkingDetails(int capacity, int occupied, int hours) {

    if (capacity <= 0 || occupied < 0 ||
        occupied > capacity || hours < 0) {

        printf("Invalid Input");
        return;
    }

    int available = capacity - occupied;

    float percentage =
        ((float)occupied / capacity) * 100;

    float fee = hours * 20;

    printf("Available Slots: %d\n", available);
    printf("Occupancy: %.1f%%\n", percentage);
    printf("Parking Fee: Rs. %.2f\n", fee);

    if (available == 0)
        printf("Parking Full\n");
    else
        printf("Slots Available\n");
}

int main() {

    parkingDetails(50, 35, 3);

    return 0;
}
```

### Output

```text
Available Slots: 15
Occupancy: 70.0%
Parking Fee: Rs. 60.00
Slots Available
```

# 7. JAVA CODE GENERATION USING CHATGPT

### Prompt

"Act as a Java Developer. Develop a Smart Parking Management System using Java. Accept total parking slots, occupied slots, and parking hours. Calculate available parking spaces, occupancy percentage, and parking fees at Rs.20 per hour. Use Scanner and input validation."

### ChatGPT Generated Output

```java
import java.util.Scanner;

public class SmartParking {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int total, occupied, hours;

        System.out.print("Enter total slots: ");
        total = sc.nextInt();

        System.out.print("Enter occupied slots: ");
        occupied = sc.nextInt();

        System.out.print("Enter parking hours: ");
        hours = sc.nextInt();

        if (total <= 0 || occupied < 0 ||
            occupied > total || hours < 0) {

            System.out.println("Invalid Input");

        } else {

            int available = total - occupied;

            double occupancy =
                ((double) occupied / total) * 100;

            double fee = hours * 20;

            System.out.println("Available Slots: " + available);
            System.out.println("Occupancy: " + occupancy + "%");
            System.out.println("Parking Fee: Rs. " + fee);

            if (available == 0)
                System.out.println("Parking Full");
            else
                System.out.println("Slots Available");
        }

        sc.close();
    }
}
```

### Output

```text
Enter total slots: 50
Enter occupied slots: 35
Enter parking hours: 3

Available Slots: 15
Occupancy: 70.0%
Parking Fee: Rs. 60.0
Slots Available
```

# 8. JAVA CODE GENERATION USING CLAUDE AI

### Prompt

"Act as a professional Java programmer. Create a Smart Parking Slot Management application using Java methods. Validate the number of parking slots and occupied vehicles. Calculate available slots, parking occupancy, and parking charges at Rs.20 per hour. Display whether parking is full or available."

### Claude AI – Representative Code Output

```java
import java.util.Scanner;

public class ParkingSystem {

    static void calculateParking(
        int capacity, int occupied, int hours) {

        if (capacity <= 0 || occupied < 0 ||
            occupied > capacity || hours < 0) {

            System.out.println("Invalid Input");
            return;
        }

        int available = capacity - occupied;

        double occupancy =
            (occupied * 100.0) / capacity;

        double fee = hours * 20;

        System.out.println("Available Slots: " + available);
        System.out.println("Occupancy: " + occupancy + "%");
        System.out.println("Parking Fee: Rs. " + fee);

        System.out.println(
            available == 0 ? "Parking Full" : "Slots Available"
        );
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter total slots: ");
        int total = sc.nextInt();

        System.out.print("Enter occupied slots: ");
        int occupied = sc.nextInt();

        System.out.print("Enter parking hours: ");
        int hours = sc.nextInt();

        calculateParking(total, occupied, hours);

        sc.close();
    }
}
```

### Output

```text
Enter total slots: 50
Enter occupied slots: 35
Enter parking hours: 3

Available Slots: 15
Occupancy: 70.0%
Parking Fee: Rs. 60.0
Slots Available
```

# 9. MULTIPLE AI TOOLS – API INTEGRATION USING PYTHON

### Explanation

Python can connect with multiple AI tools using their APIs. In this experiment, OpenAI and Claude APIs are used to generate programming solutions using the same prompt.

### Install Required Packages

```bash
pip install openai anthropic
```

### Python API Integration Code

```python
import os
import json
from openai import OpenAI
from anthropic import Anthropic

PROMPT = """
Act as a professional programmer.

Create a Smart Parking Management System.

Requirements:
- Accept total parking slots.
- Accept occupied parking slots.
- Accept parking duration.
- Calculate available slots.
- Calculate occupancy percentage.
- Calculate fee at Rs.20 per hour.
- Validate inputs.
- Generate Python, C and Java programs.
- Explain possible bugs and unit tests.
"""

def get_chatgpt_output():
    client = OpenAI(
        api_key=os.environ["OPENAI_API_KEY"]
    )

    response = client.responses.create(
        model=os.getenv("OPENAI_MODEL", "gpt-6.2-astra"),
        input=PROMPT
    )

    return response.output_text


def get_claude_output():
    client = Anthropic(
        api_key=os.environ["ANTHROPIC_API_KEY"]
    )

    response = client.messages.create(
        model=os.getenv("CLAUDE_MODEL", "claude-opus-5-5"),
        max_tokens=4000,
        messages=[
            {
                "role": "user",
                "content": PROMPT
            }
        ]
    )

    return "\n".join(
        block.text
        for block in response.content
        if block.type == "text"
    )


results = {}

for name, function in [
    ("ChatGPT", get_chatgpt_output),
    ("Claude", get_claude_output)
]:
    try:
        results[name] = function()
        print(name, "Output Generated Successfully")

    except Exception as error:
        results[name] = "Error: " + str(error)
        print(name, "API Error:", error)


with open("ai_comparison.json", "w", encoding="utf-8") as file:
    json.dump(results, file, indent=4)

print("AI comparison results saved successfully.")
```

**Note:** This script requires valid API keys and available API model access. It generates actual responses when executed. Never upload API keys to GitHub.

### Working Explanation

1. Python connects to ChatGPT using the OpenAI API.
2. The same prompt is sent to Claude using the Anthropic API.
3. Both AI tools generate programming solutions.
4. The responses are collected.
5. The results are stored in a JSON file.
6. The outputs can be compared based on code quality and correctness.

# 10. BUG IDENTIFICATION AND DEBUGGING

### Definition

Debugging is the process of identifying and correcting errors in a program to improve its reliability.

### Common Bugs Identified

| Bug | Problem | Solution |
|---|---|---|
| Zero Capacity | Division by zero may occur. | Validate capacity before calculation. |
| Negative Slots | Negative occupied slots are invalid. | Reject negative values. |
| Occupied Slots Exceed Capacity | Available slots become negative. | Check occupied slots against capacity. |
| Negative Parking Hours | Incorrect parking fee may be calculated. | Validate parking duration. |
| Invalid Input | Text input may cause runtime errors. | Add input validation and exception handling. |

### Corrected Python Code

```python
def calculate_parking(capacity, occupied, hours):

    if capacity <= 0:
        raise ValueError("Invalid capacity")

    if occupied < 0 or occupied > capacity:
        raise ValueError("Invalid occupied slots")

    if hours < 0:
        raise ValueError("Invalid parking hours")

    available = capacity - occupied
    occupancy = occupied * 100 / capacity
    fee = hours * 20

    return available, occupancy, fee


try:
    result = calculate_parking(50, 35, 3)

    print("Available Slots:", result[0])
    print("Occupancy:", result[1], "%")
    print("Parking Fee: Rs.", result[2])

except ValueError as error:
    print("Error:", error)
```

# 11. CODE OPTIMIZATION

Code optimization improves the efficiency, readability, and maintainability of a program.

### Optimization Techniques

1. Use reusable functions.
2. Avoid repeated calculations.
3. Use meaningful variable names.
4. Validate inputs before processing.
5. Remove unnecessary statements.
6. Handle invalid inputs properly.

### Benefits

- Improves readability.
- Reduces unnecessary operations.
- Makes code reusable.
- Improves maintainability.
- Reduces programming errors.

# 12. TIME AND SPACE COMPLEXITY ANALYSIS

| Operation | Time Complexity |
|---|---|
| Input Validation | O(1) |
| Available Slot Calculation | O(1) |
| Occupancy Calculation | O(1) |
| Parking Fee Calculation | O(1) |
| Status Checking | O(1) |
| **Overall Time Complexity** | **O(1)** |

**Space Complexity: O(1)**

### Explanation

The program performs a fixed number of calculations and uses a constant number of variables. Therefore, its time complexity and auxiliary space complexity are O(1).

# 13. UNIT TESTING

Unit testing checks whether a program produces correct results for different input conditions.

### Test Cases

| Test Case | Capacity | Occupied | Hours | Expected Result |
|---|---:|---:|---:|---|
| TC01 | 50 | 35 | 3 | 15 available, Rs.60 |
| TC02 | 50 | 50 | 2 | Parking Full, Rs.40 |
| TC03 | 50 | 0 | 1 | 50 available, Rs.20 |
| TC04 | 0 | 0 | 2 | Invalid capacity |
| TC05 | 50 | 55 | 2 | Invalid occupied slots |
| TC06 | 50 | 30 | -1 | Invalid parking hours |

### Python Unit Test Code

```python
import unittest

def calculate_parking(capacity, occupied, hours):

    if capacity <= 0:
        raise ValueError("Invalid capacity")

    if occupied < 0 or occupied > capacity:
        raise ValueError("Invalid occupied slots")

    if hours < 0:
        raise ValueError("Invalid parking hours")

    available = capacity - occupied
    occupancy = occupied * 100 / capacity
    fee = hours * 20

    return available, occupancy, fee


class TestParking(unittest.TestCase):

    def test_normal(self):
        self.assertEqual(
            calculate_parking(50, 35, 3),
            (15, 70.0, 60)
        )

    def test_full(self):
        self.assertEqual(
            calculate_parking(50, 50, 2),
            (0, 100.0, 40)
        )

    def test_empty(self):
        self.assertEqual(
            calculate_parking(50, 0, 1),
            (50, 0.0, 20)
        )

    def test_zero_capacity(self):
        with self.assertRaises(ValueError):
            calculate_parking(0, 0, 2)

    def test_invalid_occupied(self):
        with self.assertRaises(ValueError):
            calculate_parking(50, 55, 2)

    def test_negative_hours(self):
        with self.assertRaises(ValueError):
            calculate_parking(50, 30, -1)


if __name__ == "__main__":
    unittest.main()
```

### Expected Test Output

```text
......
Ran 6 tests

OK
```

# 14. COMPARISON OF CHATGPT AND CLAUDE AI

| Evaluation Criteria | ChatGPT | Claude AI |
|---|---|---|
| Code Generation | Simple function-based programs. | Reusable method-based programs. |
| Python Readability | Easy to understand. | Clear function structure. |
| C Programming | Uses direct conditional statements. | Uses reusable functions. |
| Java Programming | Uses Scanner and conditions. | Uses a separate calculation method. |
| Input Validation | Validates the main input conditions. | Validates inputs before calculation. |
| Code Reusability | Good | Good |
| Explanation | Beginner-friendly. | Structured explanation. |

### Observation

Both AI tools can generate programming solutions for the Smart Parking Management System.

ChatGPT provides simple and understandable code, while the Claude sample uses reusable functions and structured programming.

The generated outputs should be compiled and tested before deciding which implementation is better.

# 15. MANUAL CODING VS AI-ASSISTED CODING

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code Generation | Written manually. | Initial code generated using AI. |
| Development Time | Requires manual effort. | Reduces initial coding effort. |
| Debugging | Errors identified manually. | AI suggests possible corrections. |
| Optimization | Programmer improves code. | AI recommends improvements. |
| Unit Testing | Test cases created manually. | AI can generate test cases. |
| Learning | Develops independent coding skills. | Provides coding explanations. |
| Accuracy | Depends on programmer skills and testing. | Requires human verification. |

### Analysis

Manual coding helps programmers improve logical thinking and independent problem-solving skills.

AI-assisted coding helps generate programs quickly, identify possible bugs, and suggest improvements.

Both approaches can be combined to improve software development.

# 16. CODE QUALITY ANALYSIS

The generated programs are evaluated using the following criteria:

1. **Correctness:** The calculations should produce correct results.
2. **Readability:** Code should be easy to understand.
3. **Reusability:** Functions and methods should be reusable.
4. **Error Handling:** Invalid inputs should be handled properly.
5. **Efficiency:** Unnecessary calculations should be avoided.
6. **Maintainability:** The program should be easy to modify and update.

### Overall Observation

Python provides simple and readable code. C provides a straightforward procedural implementation. Java provides structured code using methods and classes.

Both AI tools can help generate alternative implementations, but human verification is required to ensure correctness.

# CONCLUSION

In this experiment, AI-assisted programming and debugging were performed using the Smart Parking Slot Management System.

ChatGPT and Claude AI were used as programming assistants to generate Python, C, and Java programs. The generated code was analyzed for possible errors, optimized, and tested using unit test cases.

The time and space complexity of the program were also analyzed. Finally, manual coding and AI-assisted coding were compared based on development time, code quality, debugging, optimization, and testing.

The experiment demonstrated that AI tools can support programmers in code generation, debugging, optimization, and software testing. However, the generated programs must be verified before implementation.

# RESULT

Thus, the Smart Parking Slot Management System was successfully developed using AI-assisted programming. Python, C, and Java programs were generated, possible bugs were identified, code was optimized, complexity was analyzed, and unit test cases were prepared. ChatGPT and Claude AI were compared to understand the role of multiple AI tools in software development.
