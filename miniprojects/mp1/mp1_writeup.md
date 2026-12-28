# MP1 Reflection

## 1. Which strategy won, and on what dimension?
I would choose the structured prompt. AZero-shot, few-shot and structured tied on accuracy at 2.9 out of 3, with chain-of-thought at 2.7, but structured and few-shot returned the years in exactly the right form 90% of the time, against 70% for zero-shot and 40% for chain-of-though. Structured was also the fastest, though only slightly. Most importantly, when the information was missing, it returned null instead of inferring something. Its weakness is that it follows instructions quite literally, which can be misleading when information is implied rather than stated. For example, Hooli's posting said "no prior experience required", which implies 0 years, but the prompt returned null because no number was written.

## 2. What surprised me?
I assumed that letting the model spend more time reasoning would give much better results. Instead, chain-of-thought was the slowest at 2.7 seconds, had the lowest accuracy at 2.7 out of 3, and returned the years in the right form only 40% of the time. On j10, it correctly reasoned that no years were stated, but still wrote a sentence instead of null. I think this happened because the prompt asked for JSON but never said that the years should be a whole number or null. The two prompts that showed or stated this both scored 90%.


## 3. Which strategy would I use first for my capstone?
I haven’t finalised my capstone yet, but I expect it to be an assistant that answers questions from a set of documents, such as a company’s HR policies. I would start with the structured prompt, because in this project it returned null instead of inventing an answer when information was missing. That matters here because a made-up answer could lead an employee to act on a policy that doesn’t exist. Having seen it take a rule too literally on the Hooli posting, I would also test it on questions where the answer is implied rather than stated.

## 4. What would I try next with another day?
With another day, I would rewrite the chain-of-thought prompt so that it states the exact format, including that years must be a whole number or null, and run it again on the same postings. This would test whether the missing format was the real cause of its low score. If I'm right, I would expect its "years exact" result to rise from 40% towards the 90% that few-shot and structured achieved