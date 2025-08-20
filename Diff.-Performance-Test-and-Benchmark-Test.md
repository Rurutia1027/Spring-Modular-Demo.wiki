## Performance Test 
**Goal**: Measure how our application behaves under **expected** or **realistic workloads**, often simulating actual business scenarios. 
- Focuses on **end-to-end** user experience or business processes.
- Can involve multiple layers: HTTP endpoints, DB calls, message queues, etc. 
- Examples: 
> Hitting the /checkout APi with 1000 concurrent users. 
> Simulating a complete user login -> fetch dashboard -> submit order. 

- Metrics: Response time throughput, error rate, SLA compliance. 
- Tools: k6, Gatling, JMeter 

**Performance Test Closer to business layer, because you’re testing real workflows, not just raw code execution.**. 

## Benchmark 
**Goal**: Measure the **raw performance** of a **component** or **method**, usually in isolation. 
- Often focus on internal code efficiency. 
- Example: 
> Measuring how fast `shortLinkService#createShortLink()` executes. 
> Testing DB query execution time under controlled conditions. 
- Metrics: Time per operation, memory usage, CPU cycle. 
- Tools: JMH (Java Microbenchmark Harness), Go Bench, ptest-benchmark. 

**Benchmark Less about business flows, more about code-level performance.**

