* The point of RA: SQL says what data to get, RA says how to get it, and the RA with algorithms (the physical plan) fully describes the execution.
* Some queries can be expressed in different ways, and RA specifies the order of operations, which can largely determine how efficient the query plan will be. RA equivalences let us simplify queries, make queries faster, and explore equivalent RA plans. Typically, you can design the best queries if you perform the select operation as early as possible.
    * $π_{A}(π_{A,B}(R1)) = {{π_{A}}}(R1)$
    * $π_{A}(R1 ∪ R2) = {{π_{A}(R1)}} ∪ {{π_{A}(R2)}}$
    * $σ_{c}(π_{A}(R1)) = π_{A}({{σ_{c}(R1)}})$.
    * ${{σ_{c OR d}}}(R1) = σ_{c}(R1) ∪ σ_{d}(R1)$.

## Exercise
Given the following info
* `Student(studId, lastName, fistName, major, credits)`
* `Class(classNumber, facId, schedule, room)`
* `Faculty(facId, name, department, rank)`
* `Enroll(studId, classNumber, grade)`
* `T(Student) = 10,000`, `V(lastName) = 9,500`, `V(major) = 10`, `Range(credits) = [1, 126)`
* `T(Enroll) = 50,000`, `V(studId) = 10,000`, `V(classNumber) = 200`

Estimate the number of tuples in the output of each RA operator.
* `SELECT studId, lastName FROM Student` outputs {{10,000}} tuples.
* `SELECT DISTINCT lastName FROM Student` outputs {{9,500}} tuples.
* Aggregate grouped by major: `SELECT major, AVG(credits) FROM Student GROUP BY major` outputs {{10}} tuples.
* `WHERE studId = 1111` (assume 1111 exists): {{1}} tuple.
* `WHERE lastname = 'Happy'` (assume distinct values are uniformly distributed, 'Happy' exists, and without the assumption the estimate is impossible): selectivity factor `1 / V(attr)`, so `T(R) × 1 / V(attr)` = {{`10000 × 1/9500 ≈ 1.05`}} tuples.
* `WHERE credits < 30` (assume uniformly distributed and continuous): selectivity factor = (selection range) / (total range), so `T(R) × (val − min) / (max − min)` = {{`10000 × (30 − 1) / (126 − 1) ≈ 2320`}} tuples.
* `WHERE credits < 30 AND lastname = 'Happy'`: hard to say. If the conditions are disjoint, {{0}} tuples. If independent, multiply the estimates, {{`≈ 0.244`}} tuples. If they fully overlap, take the minimum of the estimates, {{`≈ 1.053`}} tuples. Assume independent unless you know for sure there is full overlap, so the answer is 0.244 tuples.
* `WHERE credits < 30 OR lastname = 'Happy'`: if the conditions are disjoint, add the estimates, {{`≈ 2321`}} tuples. If they fully overlap, take the maximum of the estimates, {{`≈ 2320`}} tuples. Assume disjoint unless you know for sure there is full overlap, so the answer is 2321 tuples.
* Cartesian product `SELECT * FROM Student, Enroll`: no selectivity factor (no `WHERE` clause), so `T(Student) × T(Enroll)` = {{`10000 × 50000`}} tuples.
* Natural join `SELECT * FROM Student NATURAL JOIN Enroll`: at most `T(Student) × T(Enroll)`, but we can do better. Start with the Cartesian product, then apply `σ_Student.studId = Enroll.studId`. The selectivity factor is `1 / max{V(Student, studId), V(Enroll, studId)}` (assume full overlap, so only the studIds of the smaller relation matter), giving `T(Student) × T(Enroll) / max{V(Student, studId), V(Enroll, studId)}` = {{`10000 × 50000 / max{10000, 10000} = 50000`}} tuples.
