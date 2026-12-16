# 365-Day Programming Practice Roadmap

**Purpose:** Build transferable programming skills through short, practical daily exercises. The roadmap is language-independent where possible; use one primary language first, then repeat selected tasks in another language to compare concepts.

## How to use each 10-minute session

- **3 minutes — Understand:** Read the task and identify the concept.
- **5 minutes — Implement:** Write the solution yourself and run it.
- **2 minutes — Reflect:** Test an edge case and write one sentence about what you learned.

Some tasks, especially capstone and advanced topics, may need more than 10 minutes. Split them across sessions rather than rushing.

## Rules for every task

1. Try before looking up a solution. Use documentation when needed.
2. Test at least one normal case and one edge case.
3. Explain the idea in your own words.
4. Commit meaningful progress to Git.
5. If stuck, record the question and continue with a smaller step.
6. Never use real passwords, payment-card data, or other sensitive information in practice exercises.

## Roadmap

### Phase 1 — Programming Fundamentals (Days 1–45)

1. Set up your language, editor, and project folder; print “Hello, world!”
2. Declare variables for a name, age, and city; print them clearly.
3. Explore the language’s main primitive data types.
4. Convert a string to an integer and handle an invalid conversion.
5. Convert an integer to a floating-point number and back.
6. Convert values to strings and combine them in a sentence.
7. Create and use Boolean values.
8. Use arithmetic operators to calculate a shopping total.
9. Use comparison operators to compare two numbers.
10. Use logical AND, OR, and NOT in simple conditions.
11. Use assignment and compound-assignment operators.
12. Ask for user input and display a personalized response.
13. Validate that numeric input can be converted safely.
14. Use an if/else statement to classify a number as positive, negative, or zero.
15. Use a conditional to determine whether a number is even or odd.
16. Find the greatest of three numbers using comparisons.
17. Use a switch/match statement to convert a digit into a word.
18. Use a for loop to count from 1 to 10.
19. Use a while loop to repeat until a condition is met.
20. Loop through a collection without manually managing an index.
21. Loop through a collection while displaying each index and value.
22. Use a loop to calculate the sum of numbers from 1 to n.
23. Use a loop to calculate a factorial.
24. Print a multiplication table for a user-provided number.
25. Use nested loops to print a simple number pattern.
26. Use break to stop a loop when a target is found.
27. Use continue to skip values that do not meet a condition.
28. Write a function that returns the sum of two numbers.
29. Write functions for subtraction, multiplication, and division.
30. Add parameter and return types where the language supports them.
31. Write a function that returns the square and cube of a number.
32. Write a function that returns the greatest of three numbers.
33. Write a function that converts Celsius to Fahrenheit.
34. Write a function that checks whether a year is a leap year.
35. Write a function that calculates the area of a rectangle.
36. Use default parameters or optional arguments.
37. Return multiple related values using the language’s idiomatic approach.
38. Separate a small program into reusable functions.
39. Trace a short program by hand and predict its output.
40. Fix three intentional syntax or runtime errors.
41. Read an error message and identify its file, line, and cause.
42. Add comments that explain why a non-obvious decision was made.
43. Write a small command-line calculator using functions.
44. Test the calculator with normal, boundary, and invalid inputs.
45. Summarize the concepts learned and explain your calculator without looking at the code.

### Phase 2 — Strings, Collections, and Data Manipulation (Days 46–90)

46. Find the length of a string and access characters by index.
47. Convert a string to uppercase and lowercase.
48. Remove leading and trailing whitespace from a string.
49. Capitalize a name using the language’s built-in string tools.
50. Split a sentence into words using a delimiter.
51. Join a list of words into a single sentence.
52. Reverse a string using a built-in operation.
53. Reverse a string using a loop.
54. Check whether a string is a palindrome, ignoring letter case.
55. Count the number of vowels in a string.
56. Count the occurrences of each character in a string.
57. Find and display unique characters in a string.
58. Check whether one string contains another.
59. Replace selected words in a sentence.
60. Format a number as currency or with a fixed number of decimals.
61. Create a list/array of five numbers and print every element.
62. Add and remove elements from a list/array.
63. Find the minimum, maximum, and sum of a numeric collection.
64. Calculate the average of a collection of numbers.
65. Remove duplicate values while preserving order.
66. Convert a list/array to a set and explain what changes.
67. Find the intersection of two sets.
68. Find the difference between two sets.
69. Create a two-dimensional list/array and access a nested element.
70. Add and remove elements from a nested collection.
71. Create a collection of key-value pairs using a map/dictionary.
72. Read, add, update, and delete entries in a map/dictionary.
73. Create an array/list of objects or records.
74. Sort a numeric collection in ascending order.
75. Sort a numeric collection in descending order.
76. Sort a collection of strings alphabetically.
77. Sort a collection of objects by one property.
78. Filter a collection using a condition.
79. Transform every element using map or its equivalent.
80. Use reduce/fold to calculate a total.
81. Find the first item that matches a condition.
82. Group items by a shared property.
83. Count how many times each word appears in a sentence.
84. Validate a string using simple character checks without regular expressions.
85. Use a regular expression to find digits in a string.
86. Check a basic email-like pattern and explain why regex alone cannot prove an address exists.
87. Validate a phone-number format after removing common separators.
88. Create an input-masking function for a phone number or postal code.
89. Build a small contact search that supports case-insensitive partial matches.
90. Test string and collection functions with empty, duplicate, and unusual inputs.

### Phase 3 — Files, Data Formats, and Practical CLI Applications (Days 91–135)

91. Create a text file and write a line to it.
92. Read a text file and print its contents.
93. Append a new line without overwriting existing content.
94. Check whether a file exists before reading it.
95. Handle a missing-file error gracefully.
96. Read a file line by line.
97. Count the lines, words, and characters in a text file.
98. Write a list of records to a CSV file.
99. Read CSV rows and display them.
100. Read a selected CSV row by its row number.
101. Find a CSV column by its header name.
102. Read a specific cell using a row and column.
103. Search CSV records by an exact field value.
104. Search CSV records using case-insensitive partial matching.
105. Add a record to a CSV file.
106. Prevent duplicate email addresses when adding a record.
107. Update a record by a unique ID.
108. Delete a record only after a confirmation prompt.
109. Display CSV records in a readable table.
110. Validate required fields before saving a record.
111. Handle commas, quotes, and newlines correctly in CSV data.
112. Read a JSON document and access its properties.
113. Create a JSON object and serialize it to a file.
114. Update a property in a JSON document and save it.
115. Handle malformed JSON with a useful error message.
116. Convert a collection of records between JSON and CSV.
117. Design a reusable file-storage module.
118. Add a backup copy before modifying a data file.
119. Restore the most recent backup safely.
120. Keep a simple change history for file updates.
121. Implement undo for the latest data change.
122. Implement redo after an undo.
123. Build a contact manager with add, view, search, update, and delete.
124. Add sorting and pagination to the contact manager.
125. Make table output adapt to narrow terminal widths.
126. Add keyboard shortcuts to a command-line menu.
127. Separate input handling, validation, storage, and display logic.
128. Add automated tests for file-storage functions.
129. Test behavior when the file is empty or contains invalid records.
130. Refactor duplicated code into reusable functions.
131. Document how to install and run the CLI application.
132. Create sample data and a reset option for development.
133. Review the application for data-loss risks and fix one issue.
134. Write a short README with features, setup, and usage examples.
135. Explain the design of the application and identify one improvement.

### Phase 4 — OOP, Errors, Testing, and Code Quality (Days 136–180)

136. Create a class with two properties.
137. Create an instance of the class and read its properties.
138. Add methods that operate on an object’s data.
139. Create a constructor that initializes object state.
140. Validate constructor arguments.
141. Use instance methods and class/static methods appropriately.
142. Implement getters and setters or property accessors.
143. Use private fields or encapsulation features.
144. Create a class that inherits from a parent class.
145. Override a parent method.
146. Call parent behavior using super or its equivalent.
147. Model a relationship using composition instead of inheritance.
148. Create an interface, protocol, or abstract class.
149. Implement an interface in two different classes.
150. Use polymorphism to call the same method on different object types.
151. Create a small class-based bank account model with safe deposit and withdrawal methods.
152. Prevent invalid account operations and report useful errors.
153. Use try/catch or try/except to handle an expected failure.
154. Create and throw a custom error or exception.
155. Use finally or a resource-management construct for cleanup.
156. Distinguish a programming bug from an expected runtime error.
157. Write your first unit test for a pure function.
158. Test a function with normal, boundary, and invalid cases.
159. Use setup/teardown fixtures or their equivalent.
160. Replace a dependency with a mock or test double.
161. Write tests for a class’s public behavior.
162. Test file operations using temporary files.
163. Measure code coverage and identify an untested branch.
164. Refactor a long function into smaller functions.
165. Remove duplicated logic without changing behavior.
166. Choose clear names for variables, functions, and classes.
167. Apply the language’s formatter and basic linting rules.
168. Use constants instead of unexplained magic numbers.
169. Organize code into modules or packages.
170. Import and reuse a module from another file.
171. Document a public function with a docstring or equivalent.
172. Use version control to initialize a Git repository.
173. Commit a small, focused change with a meaningful message.
174. Create a branch, make a change, and merge it.
175. Resolve a simple merge conflict.
176. Review a diff before committing and avoid committing secrets.
177. Add a .gitignore file appropriate to the project.
178. Create a basic continuous-integration workflow that runs tests.
179. Perform a code review of your contact manager.
180. Write a short reflection on testing, maintainability, and design.

### Phase 5 — Data Structures and Algorithmic Thinking (Days 181–225)

181. Analyze the time complexity of a loop that visits every element.
182. Compare constant, linear, and quadratic growth with small examples.
183. Implement linear search.
184. Implement binary search on a sorted collection.
185. Explain why binary search requires sorted data.
186. Implement bubble sort and count its comparisons.
187. Implement selection sort.
188. Implement insertion sort.
189. Compare the three simple sorting algorithms on the same input.
190. Implement merge sort.
191. Implement quicksort.
192. Compare sorting algorithms by time and space complexity.
193. Implement a stack using a built-in collection.
194. Implement a queue using an appropriate collection.
195. Build a queue with a circular-buffer approach.
196. Implement a singly linked list node.
197. Add insertion and deletion operations to a linked list.
198. Implement traversal and search in a linked list.
199. Create a doubly linked list.
200. Implement a hash table with a simple hash function.
201. Handle hash collisions using chaining.
202. Explain the trade-offs of a hash table.
203. Create a binary tree node and link child nodes.
204. Implement pre-order, in-order, and post-order traversal.
205. Implement breadth-first traversal of a tree.
206. Implement insertion and search in a binary search tree.
207. Explain what happens when a binary search tree becomes unbalanced.
208. Represent a graph using an adjacency list.
209. Implement depth-first search.
210. Implement breadth-first search.
211. Use BFS to find the shortest path in an unweighted graph.
212. Implement Dijkstra’s algorithm for weighted graphs.
213. Explain when Dijkstra’s algorithm is not appropriate.
214. Implement topological sorting for a directed acyclic graph.
215. Implement a basic priority queue.
216. Implement a trie for prefix search.
217. Find the greatest common divisor using Euclid’s algorithm.
218. Generate prime numbers up to n using the Sieve of Eratosthenes.
219. Use recursion to solve a small problem and define its base case.
220. Compare a recursive solution with an iterative solution.
221. Use memoization to optimize a recursive function.
222. Solve a simple problem using dynamic programming.
223. Find the longest common subsequence or substring using a suitable approach.
224. Implement a union-find/disjoint-set structure.
225. Explain the time and space complexity of two algorithms you implemented.

### Phase 6 — Databases, APIs, Networking, and Backend Foundations (Days 226–270)

226. Install a relational database and connect to it from your language.
227. Create a database and a table with appropriate column types.
228. Insert a record using a parameterized query.
229. Select all records and display them.
230. Select specific columns and filter with WHERE.
231. Sort query results and limit the number of rows.
232. Update a record using its ID.
233. Delete a record using its ID and confirmation.
234. Use COUNT, MIN, MAX, and AVG aggregate functions.
235. Group records and use GROUP BY.
236. Create a primary key and explain its purpose.
237. Create a foreign key between two related tables.
238. Model a one-to-many relationship.
239. Model a many-to-many relationship using a junction table.
240. Join two tables and display related information.
241. Use a database transaction for multiple related changes.
242. Roll back a transaction after a simulated failure.
243. Create an index and explain the query it can help.
244. Compare relational tables with document collections.
245. Connect to a document database and create a collection.
246. Insert, find, update, and delete documents.
247. Validate document structure before saving.
248. Move database credentials into environment variables.
249. Build a small repository/data-access layer.
250. Create a basic HTTP server.
251. Explain the request-response cycle and common HTTP methods.
252. Create routes for listing and retrieving resources.
253. Accept and validate a JSON request body.
254. Return appropriate HTTP status codes.
255. Build a REST API endpoint that creates a record.
256. Build REST API endpoints to read, update, and delete records.
257. Consume an external API and parse its JSON response.
258. Handle network errors, timeouts, and unsuccessful status codes.
259. Add pagination to an API endpoint.
260. Add filtering and sorting query parameters.
261. Implement basic input validation and safe error responses.
262. Hash passwords using a purpose-built password-hashing library such as Argon2id or bcrypt.
263. Implement login verification without storing plaintext passwords.
264. Add role-based authorization to protect an endpoint.
265. Explain authentication versus authorization.
266. Use a session or token-based authentication approach in a small demo.
267. Understand the purpose of HTTPS, DNS, and common ports.
268. Create a simple WebSocket echo server and client.
269. Write integration tests for one API endpoint.
270. Document your API with example requests and responses.

### Phase 7 — Advanced Programming, Architecture, and Applied CS (Days 271–315)

271. Create a promise/future that resolves after a delay.
272. Chain asynchronous operations and handle errors.
273. Rewrite a callback-based operation using async/await or the language equivalent.
274. Run independent asynchronous tasks concurrently.
275. Add a timeout to an asynchronous operation.
276. Implement a debounce function.
277. Implement a throttle function.
278. Create a simple event emitter or publish-subscribe system.
279. Implement the observer pattern in a small example.
280. Implement a strategy pattern with interchangeable behaviors.
281. Implement a factory pattern for creating related objects.
282. Implement a command pattern with execute and undo.
283. Use dependency injection to make a component easier to test.
284. Draw a simple state machine for a login or order workflow.
285. Implement the state machine in code.
286. Create a producer-consumer queue.
287. Understand race conditions with a small shared-state example.
288. Protect shared state using a lock or synchronization primitive.
289. Explain deadlock and identify how to avoid it.
290. Create a worker pool or task queue.
291. Build a basic cache with a time-to-live rule.
292. Add an eviction policy such as least recently used.
293. Implement a simple rate limiter.
294. Add structured logging with levels.
295. Profile a small program and identify its slowest operation.
296. Measure memory use for two alternative data representations.
297. Create a simple benchmark and compare two implementations.
298. Build a small command-line tool that consumes an API.
299. Create a basic web page that calls your API and displays results.
300. Add form validation and useful loading/error states.
301. Explain the purpose of middleware and add one to your server.
302. Add a configuration file with environment-specific settings.
303. Containerize a small application with Docker.
304. Run your application and database together using a compose file.
305. Create a basic CI pipeline that runs tests and linting.
306. Add a database migration and apply it safely.
307. Design a simple system using a component diagram.
308. Explain caching, queues, and load balancing at a high level.
309. Implement a basic in-memory message queue.
310. Build a small notification feature using an event or queue.
311. Create a simple recommendation rule using user-item preferences.
312. Implement k-means clustering on a tiny dataset.
313. Train and evaluate a basic decision-tree model using a library.
314. Build a tiny neural network or perceptron and explain its inputs and weights.
315. Write a technical note explaining one architecture decision and its trade-offs.

### Phase 8 — Capstone, Security, and Independent Problem Solving (Days 316–365)

316. Choose a capstone problem and write a one-paragraph problem statement.
317. Identify the target users and three essential use cases.
318. Write functional requirements and non-functional requirements.
319. Sketch the main screens or command-line interactions.
320. Design the data model and identify relationships.
321. Design the API or module boundaries.
322. Create a project repository with a clear README.
323. Set up the development environment and configuration.
324. Implement the first end-to-end happy path.
325. Add input validation to the main workflow.
326. Add persistent storage.
327. Implement create and read operations.
328. Implement update and delete operations.
329. Add search, filtering, and sorting.
330. Add pagination or incremental loading.
331. Add authentication if the project requires user accounts.
332. Add authorization checks for protected actions.
333. Use parameterized database queries and review injection risks.
334. Review how secrets and sensitive data are stored.
335. Add safe password hashing if passwords are used.
336. Add rate limiting to a public-facing endpoint if relevant.
337. Add clear error handling and user-friendly messages.
338. Write unit tests for the core business logic.
339. Write integration tests for the main workflow.
340. Test invalid, missing, duplicate, and boundary inputs.
341. Test access-control rules with different user roles.
342. Add logging without exposing passwords or secrets.
343. Measure response time or execution time for a key operation.
344. Identify and fix one performance bottleneck.
345. Review accessibility and usability of the interface.
346. Review the application on a small screen or constrained terminal.
347. Add a backup and recovery strategy for important data.
348. Add database migrations or a repeatable setup script.
349. Create a Docker setup if appropriate for the project.
350. Set up automated tests in continuous integration.
351. Write installation and deployment instructions.
352. Deploy the application to a suitable test environment, if available.
353. Run a smoke test against the deployed version.
354. Ask someone to try the application and collect feedback.
355. Fix the most important issue found during feedback.
356. Review dependencies and remove unused packages.
357. Run a security checklist and address one finding.
358. Create a short demo or walkthrough of the project.
359. Write down what you would change if you rebuilt it.
360. Choose one expert topic from the roadmap and study its prerequisites.
361. Implement a small proof of concept for that expert topic.
362. Explain the proof of concept with a diagram or short note.
363. Review your Git history and identify how your code improved.
364. Write a final reflection: strengths, gaps, and next learning goals.
365. Publish the finished capstone with a clear README, screenshots, tests, and lessons learned.

## Suggested completion standard

A day is complete when you can run the solution, explain the core idea, and show at least one test. It does not need to be perfect or production-ready.

## Important security notes

- Do not store plaintext passwords.
- Do not use MD5 or SHA-1 for password storage. Use a dedicated password-hashing algorithm such as Argon2id or bcrypt through a trusted library.
- Base64 is encoding, not encryption.
- Do not store real card numbers or PINs in learning files.
- Treat email and phone validation as format checks; they do not prove ownership or deliverability.

## After Day 365

Choose a direction—web/backend, mobile, systems, data/AI, cybersecurity, or another area—and build a deeper project. Revisit the fundamentals regularly.
