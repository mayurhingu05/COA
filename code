Experiment 1: Simulate Four-Bit Carry Lookahead Adder (CLA)
Problem Statement: Simulate a 4-bit Carry Lookahead Adder to perform binary addition and generate the sum and carry output.

module cla(
    input [3:0] A, B,
    input Cin,
    output [3:0] Sum,
    output Cout
);
wire [3:0] P, G;
wire [4:0] C;
assign P = A ^ B;
assign G = A & B;
assign C[0] = Cin;
assign C[1] = G[0] | (P[0] & C[0]);
assign C[2] = G[1] |
              (P[1] & G[0]) |
              (P[1] & P[0] & C[0]);
assign C[3] = G[2] |
              (P[2] & G[1]) |
              (P[2] & P[1] & G[0]) |
              (P[2] & P[1] & P[0] & C[0]);
assign Cout = G[3] | (P[3] & C[3]);
assign Sum = P ^ C[3:0];
endmodule

// Testbench
module test;
reg [3:0] A, B;
reg Cin;
wire [3:0] Sum;
wire Cout;
cla uut(A, B, Cin, Sum, Cout);
initial begin
    A = 4'b0101;
    B = 4'b0011;
    Cin = 0;
    #10;
    $display("A = %b", A);
    $display("B = %b", B);
    $display("Sum = %b", Sum);
    $display("Carry = %b", Cout);
    $finish;
end
endmodule




Experiment 2: Simulate Booth's Algorithm for Signed Multiplication
Problem Statement: Implement Booth's Algorithm to multiply two signed binary numbers and display the final product.

def booth_multiplication(a, b, n=4):
    if not (-(1 << (n-1)) <= a < (1 << (n-1))):
        print("Multiplicand out of range")
        return
    if not (-(1 << (n-1)) <= b < (1 << (n-1))):
        print("Multiplier out of range")
        return
    mask = (1 << n) - 1
    A = 0
    M = a & mask
    Q = b & mask
    Q1 = 0
    for i in range(n):
        Q0 = Q & 1
        if Q0 == 0 and Q1 == 1:
            A = (A + M) & mask
        elif Q0 == 1 and Q1 == 0:
            A = (A - M) & mask
        sign = A & (1 << (n-1))
        combined = (A << (n+1)) | (Q << 1) | Q1
        combined >>= 1
        if sign:
            combined |= (1 << (2*n))
        Q1 = combined & 1
        Q = (combined >> 1) & mask
        A = (combined >> (n+1)) & mask
    result = (A << n) | Q
    if result & (1 << (2*n-1)):
        result -= (1 << (2*n))
    print("Product:", result)
a = int(input("Enter multiplicand: "))
b = int(input("Enter multiplier: "))
booth_multiplication(a, b)




Experiment 3: Simulate Booth's Algorithm for Division Using Restoring Method
Problem Statement: Implement the Restoring Division Algorithm to calculate the quotient and remainder of two positive integers.

def restoring_division(dividend, divisor, n=4):
    if divisor == 0:
        print("Division by zero is not allowed")
        return
    if not (0 <= dividend < (1 << n)):
        print("Dividend must be between 0 and 15")
        return
    if not (0 < divisor < (1 << n)):
        print("Divisor must be between 1 and 15")
        return
    A = 0
    Q = dividend
    for i in range(n):
        msb = (Q >> (n-1)) & 1
        A = (A << 1) | msb
        Q = (Q << 1) & ((1 << n) - 1)
        A = A - divisor
        if A < 0:
            A = A + divisor
        else:
            Q = Q | 1
    print("Quotient:", Q)
    print("Remainder:", A)
dividend = int(input("Enter Dividend: "))
divisor = int(input("Enter Divisor: "))
restoring_division(dividend, divisor)




Experiment 4: Implement a Hardwired Control Unit Based on RTL Description
Problem Statement: Implement a simple Hardwired Control Unit that generates control signals for ADD, SUB, LOAD and STORE instructions using RTL descriptions.

instruction = input(
    "Enter instruction (ADD/SUB/LOAD/STORE): "
).upper()
if instruction == "ADD":
    print("T0: MAR <- PC")
    print("T1: MDR <- Memory[MAR]")
    print("T2: AC <- AC + MDR")
elif instruction == "SUB":
    print("T0: MAR <- PC")
    print("T1: MDR <- Memory[MAR]")
    print("T2: AC <- AC - MDR")
elif instruction == "LOAD":
    print("T0: MAR <- Address")
    print("T1: MDR <- Memory[MAR]")
    print("T2: AC <- MDR")
elif instruction == "STORE":
    print("T0: MAR <- Address")
    print("T1: MDR <- AC")
    print("T2: Memory[MAR] <- MDR")
else:
    print("Invalid Instruction")




Experiment 5: Analyze the Operation of a Hardwired Control Unit Based on RTL Description
Problem Statement: Analyze different instructions and display their corresponding RTL operations and control signals.

instructions = ["ADD", "SUB", "LOAD", "STORE"]
for op in instructions:
    print("\nInstruction:", op)
    if op == "ADD":
        print("RTL: R1 = R2 + R3")
        print("Control Signals:")
        print("ALU_ADD = 1")
        print("REG_WRITE = 1")
    elif op == "SUB":
        print("RTL: R1 = R2 - R3")
        print("Control Signals:")
        print("ALU_SUB = 1")
        print("REG_WRITE = 1")
    elif op == "LOAD":
        print("RTL: R1 = Memory")
        print("Control Signals:")
        print("MEM_READ = 1")
        print("REG_WRITE = 1")
    elif op == "STORE":
        print("RTL: Memory = R1")
        print("Control Signals:")
        print("MEM_WRITE = 1")
    print("------------------------")




Experiment 6: Analyze Instruction Pipelining Hazards
Problem Statement: Analyze instruction pipelining and identify structural, data and control hazards.

instructions = [
    "LOAD R1",
    "ADD R2, R1",
    "SUB R3, R4",
    "LOAD R5",
    "STORE R5",
    "BRANCH"
]
print("Instruction Pipelining Analysis\n")
for i in range(len(instructions)):
    print("Instruction:", instructions[i])
    if i == 0:
        print("No Hazard")
    elif instructions[i].startswith("ADD R2, R1"):
        print("Data Hazard")
    elif instructions[i].startswith("STORE R5"):
        print("Data Hazard")
    elif instructions[i].startswith("LOAD R5"):
        print("Structural Hazard")
    elif instructions[i] == "BRANCH":
        print("Control Hazard")
    else:
        print("No Hazard")
    print("-------------------")




Experiment 7: Evaluate Cache Memory Performance Using Hit Ratio and Miss Penalty (FIFO)
Problem Statement: Simulate FIFO cache replacement and calculate cache hits, misses, hit ratio and miss ratio.

cache_size = int(input("Enter cache size: "))
n = int(input("Enter number of pages: "))
if cache_size <= 0 or n <= 0:
    print("Cache size and number of pages must be positive")
else:
    pages = []
    for i in range(n):
        p = int(input("Enter page: "))
        pages.append(p)
    cache = []
    hits = 0
    misses = 0
    for p in pages:
        if p in cache:
            hits += 1
            print(p, "HIT", cache)
        else:
            misses += 1
            if len(cache) == cache_size:
                cache.pop(0)
            cache.append(p)
            print(p, "MISS", cache)
    hit_ratio = hits / n
    miss_ratio = misses / n
    print("\nTotal Hits:", hits)
    print("Total Misses:", misses)
    print("Hit Ratio:", round(hit_ratio, 2))
    print("Miss Ratio:", round(miss_ratio, 2))




Experiment 8: Analyze Cache Memory Performance Using Hit Ratio and Miss Penalty (LRU)
Problem Statement: Simulate LRU cache replacement and calculate cache hits, misses, hit ratio and miss ratio.

cache_size = int(input("Enter cache size: "))
n = int(input("Enter number of pages: "))
if cache_size <= 0 or n <= 0:
    print("Cache size and number of pages must be positive")
else:
    pages = []
    for i in range(n):
        p = int(input("Enter page: "))
        pages.append(p)
    cache = []
    hits = 0
    misses = 0
    for p in pages:
        if p in cache:
            hits += 1
            cache.remove(p)
            cache.append(p)
            print(p, "HIT", cache)
        else:
            misses += 1
            if len(cache) == cache_size:
                cache.pop(0)
            cache.append(p)
            print(p, "MISS", cache)
    hit_ratio = hits / n
    miss_ratio = misses / n
    print("\nTotal Hits:", hits)
    print("Total Misses:", misses)
    print("Hit Ratio:", round(hit_ratio, 2))
    print("Miss Ratio:", round(miss_ratio, 2))




Experiment 9: Analyze Programmed I/O in a Simulated Environment
Problem Statement: Simulate Programmed I/O in which the CPU continuously checks the device status until the device is ready and then transfers data.

device_status = 0
print("PROGRAMMED I/O SIMULATION")
while device_status == 0:
    print("\nCPU: Checking device status...")
    device_status = int(
        input("Enter device status (0 = Busy, 1 = Ready): ")
    )
    if device_status == 0:
        print("Device is busy. CPU keeps waiting.")
    elif device_status != 1:
        print("Invalid status. Enter 0 or 1.")
        device_status = 0
print("\nDevice is ready!")
data = input("Enter data from device: ")
print("CPU received data:", data)
print("Programmed I/O completed.")




Experiment 10: Analyze Interrupt-Driven I/O in a Simulated Environment
Problem Statement: Simulate Interrupt-Driven I/O in which the CPU performs other tasks while waiting for an interrupt from the device.

print("INTERRUPT-DRIVEN I/O SIMULATION")
device_status = 0
while device_status == 0:
    print("\nCPU: Performing other tasks...")
    device_status = int(
        input("Enter device status (0 = Not Ready, 1 = Ready): ")
    )
    if device_status == 0:
        print("No interrupt received.")
        print("CPU continues performing other tasks.")
    elif device_status != 1:
        print("Invalid status. Enter 0 or 1.")
        device_status = 0
print("\nInterrupt received from device!")
print("CPU: Stopping current task temporarily.")
print("CPU: Executing Interrupt Service Routine (ISR).")
data = input("Enter data from device: ")
print("CPU received data:", data)
print("ISR completed.")
print("CPU: Resuming previous task.")
print("\nInterrupt-Driven I/O completed.")




Experiment 11: Evaluate the Performance of Parallel Execution on a Multi-core CPU
Problem Statement: Compare sequential and parallel execution of tasks using Python threads and calculate their execution time.

import threading
import time
def calculate(n):
    return n * n
numbers = [1, 2, 3, 4, 5]
# Sequential Execution
start = time.perf_counter(
results = []
for n in numbers:
    results.append(calculate(n))
seq_time = time.perf_counter() - start
# Parallel Execution
start = time.perf_counter()
threads = []
parallel_results = [None] * len(numbers)
def worker(index, value):
    parallel_results[index] = calculate(value)
for i, n in enumerate(numbers):
    t = threading.Thread(
        target=worker,
        args=(i, n)
    )
    threads.append(t)
    t.start()
for t in threads:
    t.join()
par_time = time.perf_counter() - start
print("Sequential Results:", results)
print("Parallel Results:", parallel_results)
print("Sequential Time:", round(seq_time, 6))
print("Parallel Time:", round(par_time, 6))
print("Number of Tasks:", len(numbers))
print("Results Verified:", results == parallel_results)




Experiment 12: Develop an Optimized Parallel Execution Strategy Using CPU and GPU Architecture
Problem Statement: Compare CPU execution with a parallel execution simulation to demonstrate how multiple workers can process tasks simultaneously.

import time
import threading
def calculate(start, end):
    total = 0
    for i in range(start, end):
        total += i
    return total
N = 1000000
# CPU Execution
start = time.perf_counter()
cpu_result = calculate(1, N + 1)
cpu_time = time.perf_counter() - start
# Parallel Execution Simulation
results = [0] * 4
def worker(index, start_num, end_num):
    results[index] = calculate(start_num, end_num)
start = time.perf_counter()
threads = []
step = N // 4
for i in range(4):
    start_num = i * step + 1
    end_num = (i + 1) * step + 1
    t = threading.Thread(
        target=worker,
        args=(i, start_num, end_num)
    )
    threads.append(t)
    t.start()
for t in threads:
    t.join()
parallel_result = sum(results)
parallel_time = time.perf_counter() - start
print("CPU Result:", cpu_result)
print("Parallel Result:", parallel_result)
print("CPU Time:", round(cpu_time, 6))
print("Parallel Time:", round(parallel_time, 6))
print("Results Verified:", cpu_result == parallel_result)




Experiment 13: Design and Optimize an Out-of-Order Execution Model to Enhance Instruction-Level Parallelism (CEP)
Problem Statement: Simulate Out-of-Order Execution by executing instructions when their dependencies are satisfied.

instructions = [
    {"name": "I1: LOAD R1", "depends": []},
    {"name": "I3: MUL R3", "depends": []},
    {"name": "I2: ADD R2", "depends": ["I1: LOAD R1"]},
    {"name": "I4: SUB R4", "depends": ["I2: ADD R2"]}
]
completed = []
execution_order = []
print("OUT-OF-ORDER EXECUTION SIMULATION\n")
while len(completed) < len(instructions):
    progress = False
    for inst in instructions:
        if inst["name"] not in completed:
            ready = True
            for dep in inst["depends"]:
                if dep not in completed:
                    ready = False
                    break
            if ready:
                print("Executing:", inst["name"])
                completed.append(inst["name"])
                execution_order.append(inst["name"])
                progress = True
    if not progress:
        print("Error: Circular dependency detected.")
        break
print("\nEXECUTION ORDER:")
for inst in execution_order:
    print(inst)
if len(completed) == len(instructions):
    print("\nAll instructions executed successfully.")




Experiment 14: Simulate Booth's Algorithm for Division Using Non-Restoring Method
Problem Statement: Implement the Non-Restoring Division Algorithm to calculate the quotient and remainder of two positive integers.

def non_restoring_division(dividend, divisor, n=4):
    if divisor == 0:
        print("Division by zero is not allowed")
        return
    if not (0 <= dividend < (1 << n)):
        print("Dividend must be between 0 and 15")
        return
    if not (0 < divisor < (1 << n)):
        print("Divisor must be between 1 and 15")
        return
    A = 0
    Q = dividend
    for i in range(n):
        # Left shift A and Q together
        msb = (Q >> (n - 1)) & 1
        A = (A << 1) | msb
        Q = (Q << 1) & ((1 << n) - 1)
        # Add or subtract divisor
        if A >= 0:
            A = A - divisor
        else:
            A = A + divisor
        # Set quotient bit
        if A >= 0:
            Q = Q | 1
    # Final correction
    if A < 0:
        A = A + divisor
    print("Quotient:", Q)
    print("Remainder:", A)
dividend = int(input("Enter Dividend: "))
divisor = int(input("Enter Divisor: "))
non_restoring_division(dividend, divisor)
