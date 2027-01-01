# Train Consist Management App

The Train Consist Management App is a console-based Java application that simulates how a railway system manages a train’s consist, which is a collection of bogies attached to an engine.

The application supports:

- Passenger bogies (Sleeper, AC Chair, First Class) with seat capacity tracking
- Goods bogies (Rectangular, Cylindrical) with cargo type and safety constraints
- Tracking composition, capacity, cargo types, and safety compliance

Each use case introduces one or more Java concepts through a realistic railway Scenario.

---

## UC1: Initialize Train and Display Consist Summary

### Goal

Initialize the Train Consist Management App and display the initial state of the train.

**Actor:** User

### Flow

1. User runs the program
2. Application prints welcome message
3. Train consist is initialize
4. Initial bogie count is displayed
5. Program continues.

### Key Concepts Used in UC1

- Class – A Java class acts as a container to hold program data and logic. The Train App logic lives inside a class.
- Main Method – Entry point of the Java application with the signature:
  `public static void main(String[] args)`
- Static Keyword – Allows the JVM to invoke main() without creating an object instance.
- ArrayList – A resizable list implementation from the Java Collections Framework used to store bogies dynamically. Unlike arrays, its size can grow at runtime.
- List Interface – Provides abstraction over different List implementations such as ArrayList and LinkedList.
- Console Output – Using System.out.println() to display application messages and consist summary.
- Dynamic Initialization – Creating an empty collection that will later be populated as bogies are added.

### Key Requirements

- Create a Java class for the Train App.
- Implement main() as the program entry point.
- Print a welcome message such as:
  `=== Train Consist Management App ===`
- Initialize an empty List using ArrayList.
- Display the initial bogie count using size().

### Key Benefits

- Introduces application startup flow.
- Teaches students where execution begins.
- Demonstrates why dynamic collections are needed instead of fixed arrays.
- Creates the foundation for all subsequent use cases.

---

## UC2: Add Passenger Bogies to Train (ArrayList Operations)

### Drawback of UC1 Approach

In UC1, the train consist is initialized but contains no bogies.
There is no way yet to add, remove, or inspect bogies dynamically.

To simulate a real railway system, the application must support operations such as:

- Adding passenger bogies
- Removing bogies
- Checking whether a bogie exists

This leads us to use ArrayList operations.

### Goal

Allow dynamic insertion and removal of passenger bogies using ArrayList.

Please refer to the code snapshot below to write your code

**Actor:** User

### Flow

1. User runs program
2. Passenger bogies are added
3. Bogies are displayed
4. A bogie is removed
5. Existence is checked
6. Program continues

### Key Concepts Used in UC2

- ArrayList – A resizable collection that allows insertion and deletion at runtime.
- add() Method – Inserts elements into the list.
- remove() Method – Deletes elements from the list.
- contains() Method – Checks whether a given element exists in the list.
- Insertion Order Preservation – ArrayList maintains the order in which elements are added.
- CRUD Operations – Create, Read, Update, Delete operations on collections.

### Key Requirements

- Create an ArrayList<String> for passenger bogies.
- Add bogies: Sleeper, AC Chair, First Class.
- Print the list after insertion.
- Remove one bogie (for example AC Chair).
- Use contains() to check if Sleeper exists.
- Print final list state.

### Key Benefits

- Demonstrates real-world list management.
- Shows how collections grow dynamically.
- Introduces CRUD behavior on data structures.
- Helps students visualize how bogies are attached and detached.

---

## UC3: Track Unique Bogie IDs (Set – HashSet)

### Drawback of UC2 Approach

In UC2, bogies are stored in a List. However, a List allows duplicate values, which is dangerous in a railway system.

For example, two bogies could accidentally be registered with the same ID:
BG101, BG101
This violates business rules and can cause inconsistent train formation.

To enforce uniqueness, we introduce the Set data structure.

### Goal

Ensure no duplicate bogie IDs are added to the train.

**Actor:** User

### Flow

- User adds bogie IDs
- System inserts into HashSet
- Duplicates are ignored
- Unique IDs are displayed.

### Key Concepts Used in UC3

- HashSet – Stores unique elements.
- Set Interface – Collection type that does not allow duplicate elements.
- HashSet – Implementation of Set that stores elements using hashing for fast access.
- add() Method – Inserts values into the set.
- Automatic Deduplication – HashSet ensures uniqueness without manual checks.
- Unordered Storage – Elements are not stored using index positions.

### Key Requirements

- Create a HashSet<String> for bogie IDs.
- Add duplicate values intentionally.
- Print the final set.
- Observe that duplicates are removed automatically.

### Key Benefits

- Enforces business constraints.
- Prevents data corruption.
- Teaches students when to use Set instead of List.
- Introduces uniqueness as a real-world requirement.

---

## UC4: Maintain Ordered Bogie IDs (TreeSet & SortedSet)

### Drawback of UC3 Approach

In UC3, we ensured the uniqueness of bogie IDs using HashSet.
While this solves duplication, it introduces a new problem:

- HashSet does not preserve order.
- A train consist must follow a physical sequence:
  Locomotive → Passenger → Cargo → Guard Coach.

With HashSet, the arrangement becomes unpredictable, which is unacceptable for real-world train formation.

So, we need a structure that:

- ✔ Maintains insertion order
- ✔ Supports fast insertion/removal
- ✔ Models real train chaining

This leads us to LinkedList.

### Goal

Ensure no duplicate bogie IDs are added to the train.

**Actor :** User

### Flow

1. User adds bogie IDs
2. System inserts into HashSet
3. Duplicates are ignored
4. Unique IDs are displayed.

### Key Concepts Used in UC4

- LinkedList – A doubly linked list implementation of the List interface where elements are connected using node references instead of indexes.
- Node Structure Concept – Each element contains data and links to previous and next nodes, enabling efficient insertions and deletions.
- addFirst() / addLast() – Methods to attach bogies at the beginning or end of the train.
- add(index, element) – Inserts a bogie in the middle of the consist.
- removeFirst() / removeLast() – Detaches bogies from the head or tail.
- Order Preservation – Maintains the physical sequence of train bogies.

### Key Requirements

- Create a LinkedList<String> for the consist.
- Add bogies: Engine, Sleeper, AC, Cargo, Guard.
- Insert a Pantry Car at position 2.
- Remove the first and last bogie.
- Display the final ordered train consist.

### Key Benefits

- Models real-world chaining behavior.
- Teaches when LinkedList is better than ArrayList.
- Demonstrates insertion and deletion efficiency.
- Helps students visualize node-based structures.

---

## UC5: Preserve Insertion Order of Bogies (LinkedHashSet)

### Drawback of UC4 Approach

In UC4, we maintained order using LinkedList.
However, train yards often perform last-minute attachments and emergency removals, where the last attached bogie must be removed first.

Problems with plain list logic:

- No enforced removal discipline.
- Students don’t see real operational constraints.
- LIFO behavior is not modeled.

To simulate real-world rollback and last-attachment handling, we need a Stack.

### Goal

Maintain insertion order while enforcing uniqueness.

**Actor:** User

### Flow

1. User adds bogies
2. LinkedHashSet stores them
3. Formation is printed in original order

### Key Concepts Used in UC5

- LinkedHashSet – A hash table and linked list implementation of the Set interface that stores unique elements while maintaining the exact insertion order of bogies in the train formation.
- Set Interface – A collection type in Java that does not allow duplicate elements, ensuring that the same bogie cannot be attached more than once in the train consist.
- add() Method – Inserts a bogie into the formation. If the bogie already exists, the method ignores the insertion automatically, protecting the train from invalid duplicate attachments.
- Automatic Deduplication – LinkedHashSet removes duplicate bogies internally without requiring manual validation logic from the developer.
- Insertion Order Preservation – Unlike HashSet, LinkedHashSet maintains the sequence in which bogies are added, allowing the train consist to reflect the real physical attachment order.
- Ordered Iteration – When iterating or printing the collection, bogies are returned in the same order they were connected to the engine.

### Key Requirements

- Create a LinkedHashSet<String> to represent the train formation.
- Attach bogies such as: Engine, Sleeper, Cargo, Guard.
- Attempt to attach a duplicate bogie intentionally (for example, Sleeper again).
- Display the final formation order using System.out.println().
- Ensure that duplicates do not appear in the output.

### Key Benefits

- Enforces real-world business rules by preventing duplicate bogies.
- Preserves physical attachment sequence of the train.
- Demonstrates how Java combines ordering with uniqueness.
- Helps students understand when LinkedHashSet is better than HashSet or List.
- Builds foundation for safe and predictable train composition logic.

---

## UC6: Map Bogie to Capacity (HashMap)

### Drawback of UC5 Approach

In UC5, the train formation stores only the names of bogies in order and ensures uniqueness.
However, a real railway system does not operate using names alone.

Each bogie has important operational attributes such as:

- Seating capacity for passenger bogies
- Load capacity for goods bogies
- Safety limits and constraints

With only a Set of strings:

- ❌ There is no way to associate data with a bogie.
- ❌ Capacity information cannot be stored.
- ❌ The system cannot perform analytics or validation.

### Goal

Associate each bogie with its seating or load capacity using a key–value mapping structure.

**Actor:** User

### Flow

1. User creates a bogie-capacity mapping.
2. System stores bogie names as keys and capacities as values.
3. Entries are inserted into a HashMap.
4. System iterates through the map.
5. Capacity details are displayed for each bogie.
6. Program continues.

### Key Concepts Used in UC6

- HashMap – A hash table based implementation of the Map interface that stores data in key–value pairs, allowing each bogie to be mapped directly to its seating or load capacity.
- Map Interface – A collection type in Java that represents a mapping between unique keys and their corresponding values, ideal for associating bogies with operational attributes.
- put() Method – Inserts a key–value pair into the map, where the bogie name becomes the key and the capacity becomes the value.
- Key–Value Association – Models real-world relationships by binding a bogie to its property, such as binding "Sleeper" to 72 seats.
- entrySet() Iteration – Provides a view of the entire map as a set of entries, allowing iteration over both keys and values together.
- Fast Lookup Using Keys – HashMap allows constant-time retrieval of capacity using a bogie name as the key, making planning and validation efficient.

### Key Requirements

- Create a HashMap<String, Integer> to store bogie-capacity information.
- Insert capacity values for bogies such as Sleeper, AC Chair, and First Class.
- Use the put() method to map each bogie to its capacity.
- Iterate over the map using entrySet().
- Display each bogie along with its corresponding capacity.

### Key Benefits

- Models real-world attribute mapping in software systems.
- Introduces key–value data representation instead of flat collections.
- Enables fast lookup and validation of bogie properties.
- Prepares students for enterprise data modeling patterns.
- Builds the foundation for analytics and planning use cases in later UCs.

---

## UC7: Sort Bogies by Capacity (Comparator)

### Drawback of UC6 Approach

In UC6, the system can store each bogie along with its capacity using a HashMap.
However, the data is still unordered from a planning perspective.

In real railway operations, administration often needs to:

- Identify high-capacity bogies first.
- Arrange bogies for optimal usage.
- Compare passenger capacity across classes.

With only storage:

- ❌ Bogies are not ranked.
- ❌ There is no logical ordering.
- ❌ Planning and reporting become difficult.

For example, knowing that Sleeper has 72 seats and AC Chair has 56 seats is useful,
but it is more useful to see them sorted by capacity.

To introduce ordering based on business logic, we use Comparator for custom sorting of objects.

### Goal

Sort passenger bogies based on their seating capacity using a custom Comparator.

Please refer to the code snapshot below to write your code

**Actor:** User

### Flow

1. User creates passenger bogie objects.
2. Bogies are stored in a List.
3. System applies a Comparator to sort by capacity.
4. Sorted bogies are displayed in order.
5. Program continues.

### Key Concepts Used in UC7

- Comparator Interface – A functional interface in Java used to define custom comparison logic so that objects can be ordered based on business rules instead of natural ordering.
- Custom Objects – Bogies are modeled as Java objects with properties such as name and capacity, allowing richer behavior than simple strings.
- List Collection – Stores multiple bogie objects dynamically so that sorting and iteration can be applied easily.
- sort() Method – Applies the Comparator logic to rearrange elements in the list according to the defined comparison criteria.
- Lambda Expressions – Provide a concise way to express comparison logic without creating separate classes.
- Separation of Data and Logic – Keeps bogie data independent from sorting behavior, improving maintainability and clarity.

### Key Requirements

- Create a Bogie class with fields such as name and capacity.
- Create a List<Bogie> to store passenger bogies.
- Add bogies like Sleeper, AC Chair, and First Class with capacities.
- Use Comparator.comparingInt() to define sorting based on capacity.
- Sort the list and display the sorted bogies.

### Key Benefits

- Introduces object-based collection handling instead of primitive lists.
- Teaches students how to apply business rules during sorting.
- Improves train planning and capacity analysis.
- Demonstrates clean separation between data structure and behavior.
- Prepares students for enterprise-level collection processing.

---

## UC8: Filter Passenger Bogies Using Streams

### Drawback of UC7 Approach

In UC7, bogies are sorted based on seating capacity using Comparator.
While sorting organizes data, it does not allow the system to select specific bogies based on conditions.

In real railway operations, administrators often need to:

- Display only high-capacity bogies.
- Exclude low-capacity or special-purpose bogies.
- Apply business rules dynamically.

Using traditional loops:

- ❌ Code becomes verbose and imperative.
- ❌ Logic is mixed with iteration.
- ❌ Harder to read and maintain.

For example, manually looping through each bogie to check capacity adds boilerplate code and hides the business intent.

To express filtering logic clearly and concisely, we introduce the Java Stream API

### Goal

Filter passenger bogies using Stream pipelines based on seating capacity.

**Actor:** User

### Flow

1. User creates a list of bogies.
2. The system converts the list into a stream.
3. filter() is applied with a condition.
4. Matching bogies are collected into a new list.
5. Filtered bogies are displayed.
6. Program continues.

### Key Concepts Used in UC8

- Stream API – A modern Java feature that processes collections in a declarative style, allowing operations such as filtering, mapping, and aggregation without manual loops.
- stream() Method – Converts a collection into a stream pipeline so that functional operations can be applied to bogie data.
- filter() Operation – Selects elements that satisfy a given condition, such as capacity greater than a specific value.
- Lambda Expressions – Provide concise behavior definition for filtering logic instead of long conditional loops.
- collect() / toList() – Converts the processed stream back into a collection that can be stored or displayed.
- Declarative Programming Style – Focuses on what to do instead of how to iterate, improving readability and intent clarity.

### Key Requirements

- Reuse the Bogie list created in UC7.
- Create a stream from the list using stream().
- Apply filter(b -> b.capacity > 60) as the condition.
- Collect the result into a new list.
- Display the filtered bogies.

### Key Benefits

- Reduces boilerplate looping code.
- Improves clarity of business rules.
- Introduces functional-style programming in Java.
- Enhances maintainability of collection processing.
- Prepares students for advanced stream operations in later use cases.

### Test Case Examples:

**Stream Filtering Behavior**

The Stream API should correctly filter bogies based on the defined capacity condition. Only bogies satisfying the condition should appear in the resulting list.

**Capacity Threshold Filtering**

Bogies with seating capacity greater than the specified threshold value should be included in the filtered list, while others should be excluded.

**Multiple Matching Bogies**

When multiple bogies satisfy the filter condition, all matching bogies should be returned in the filtered result.

**No Matching Bogies**

If no bogies satisfy the filtering condition, the resulting list should be empty.

**Original Collection Integrity**

The original bogie list must remain unchanged after stream processing. The filtering operation should create a new list rather than modifying the existing one.

**Lambda Expression Execution**

The lambda expression used within the filter operation must correctly evaluate the bogie capacity condition.

### Test Case Examples:

`testFilter_CapacityGreaterThanThreshold()`

Verifies that bogies with seating capacity greater than the threshold value are returned in the filtered list.

Tests: Bogies with capacity greater than 70 appear in the result.

`testFilter_CapacityEqualToThreshold()`

Verifies that bogies with seating capacity exactly equal to the threshold value are not included in the filtered list.

Tests: Bogies with capacity equal to 70 are excluded.

`testFilter_CapacityLessThanThreshold()`

Verifies that bogies with seating capacity lower than the threshold value are excluded from the filtered list.

Tests: Bogies with capacity less than 70 do not appear in the result.

`testFilter_MultipleBogiesMatching()`

Verifies that when multiple bogies satisfy the filter condition, all matching bogies are returned.

Tests: The filtered list contains all bogies with capacity greater than the threshold.

`testFilter_NoBogiesMatching()`

Verifies behavior when no bogies satisfy the filtering condition.

Tests: The filtered list is empty.

`testFilter_AllBogiesMatching()`

Verifies behavior when all bogies satisfy the filtering condition.

Tests: The filtered list contains all bogies from the original collection.

`testFilter_EmptyBogieList()`

Verifies that filtering an empty bogie list does not cause errors.

Tests: The filtered list returned is empty.

`testFilter_OriginalListUnchanged()`

Verifies that the original bogie list remains unchanged after the filtering operation.

Tests: The original list size and contents remain the same after stream processing.

---

## UC9: Group Bogies by Type (Collectors.groupingBy)

### Drawback of UC8 Approach

In UC8, the system filters bogies based on a condition such as seating capacity.
While filtering selects relevant data, the result is still a flat list.

In real railway operations, administration often needs to:

- Separate passenger bogies from goods bogies.
- Organize bogies by category or class.
- Produce structured reports instead of raw lists.

With only filtering:

- ❌ Data is not categorized.
- ❌ Reporting becomes difficult.
- ❌ Relationships between bogies are not visible.

For example, having a list of bogies does not clearly show which are Sleeper, AC Chair, or First Class in grouped form.

### Goal

Group bogies into categories using Stream collectors.

**Actor:** User

### Flow

1. User creates a list of bogies.
2. System converts the list into a stream.
3. groupingBy() collector is applied.
4. Bogies are grouped into a Map.
5. Grouped result is displayed.
6. Program continues.

### Key Concepts Used in UC9

- Collectors.groupingBy() – A stream collector that classifies elements based on a key function and stores them into a Map where each key represents a group of bogies.
- Stream Pipeline – A sequence of operations applied on data, allowing transformation from a list into a structured grouped result.
- Map Output Structure – groupingBy produces a Map where the key represents the category and the value represents the list of bogies belonging to that category.
- Lambda Classification Logic – Defines how bogies are categorized, such as grouping by bogie name or type.
- Data Aggregation – Collects multiple elements into logical clusters for easier analysis and reporting.
- Structured Transformation – Converts flat data into hierarchical organization suitable for dashboards and planning.

### Key Requirements

- Reuse the list of Bogie objects.
- Create a stream using stream().
- Apply Collectors.groupingBy() with a classification function.
- Store the result in Map<String, List<Bogie>>.
- Print the grouped bogie structure.

### Key Benefits

- Transforms flat collections into meaningful structures.
- Supports reporting and monitoring use cases.
- Introduces advanced stream collectors.
- Improves readability and organization of data.
- Builds foundation for analytics and dashboards.

### Test Case Examples:

**Stream Grouping Behavior**
The Stream API should correctly group bogies based on their type using the Collectors.groupingBy() operation. Bogies belonging to the same category should appear together within the same group.

**Category Classification**
Bogies with identical names or types should be classified under the same key within the grouped Map structure.

**Multiple Bogies in Same Group**
When multiple bogies belong to the same category, they should be placed inside the same list associated with the group key.

**Different Bogie Categories**
Bogies belonging to different categories should be placed under separate group keys within the resulting Map.

**Empty Collection Handling**
If the bogie list is empty, the grouping operation should return an empty Map without errors.

**Original Collection Integrity**
The original bogie list should remain unchanged after performing the grouping operation.

**Map Structure Validation**
The grouped result should follow the structure Map<String, List<Bogie>>, where the key represents the bogie type and the value represents the list of bogies belonging to that type.

### Test Case Examples:

`testGrouping_BogiesGroupedByType()`
Verifies that bogies are correctly grouped based on their type using Collectors.groupingBy().

Tests: Bogies with the same name appear under the same Map key.

`testGrouping_MultipleBogiesInSameGroup()`
Verifies that when multiple bogies share the same name, they are grouped together within the same list.

Tests: Two or more bogies with the same type are stored in the same group.

`testGrouping_DifferentBogieTypes()`
Verifies that bogies with different types are separated into different groups.

Tests: Each bogie type appears as a distinct key in the resulting Map.

`testGrouping_EmptyBogieList()`
Verifies that grouping an empty bogie list does not produce errors.

Tests: The resulting Map is empty.

`testGrouping_SingleBogieCategory()`
Verifies behavior when only one bogie type exists in the list.

Tests: The Map contains only one key with a list of bogies belonging to that category.

`testGrouping_MapContainsCorrectKeys()`
Verifies that the grouped Map contains the expected bogie type keys.

Tests: Keys such as "Sleeper", "AC Chair", and "First Class" exist in the Map.

`testGrouping_GroupSizeValidation()`
Verifies that the number of bogies within each group matches the expected count.

Tests: For example, the "Sleeper" group contains two bogies if two sleeper bogies exist.

`testGrouping_OriginalListUnchanged()`
Verifies that the original bogie list remains unchanged after the grouping operation.

Tests: The original list size and contents remain the same after grouping.

---

## UC10: Count Total Seats in Train (reduce)

### Drawback of the UC9 Approach

In UC9, bogies are organized into logical groups using groupingBy().
While grouping structures the data, it does not provide numerical insight.

In real railway operations, administration often needs to:

- Know the total seating capacity of the train.
- Estimate passenger handling capability.
- Perform utilization planning.

With only grouped lists:

- ❌ No total metrics are available.
- ❌ No aggregation is performed.
- ❌ Decision-making lacks quantitative support.

For example, seeing Sleeper and AC Chair grouped is useful, but it is more useful to know how many total seats the train can offer.

To compute meaningful values, we introduce aggregation using reduce().

### Goal

Aggregate seating capacities into a single total value using Stream reduction.

**Actor:** User

### Flow

- User creates a list of bogies.
- System converts the list into a stream
- map() extracts capacity values
- reduce() sums the capacities.
- Total seating capacity is displayed.
- Program continues.

### Key Concepts Used in UC10

- map() Operation – Transforms each bogie object into its numeric capacity value so that mathematical operations can be applied.
- reduce() Method – Combines multiple values into a single result, such as summing all seat capacities into one total number.
- Method Reference – Uses concise syntax like Integer::sum to define aggregation logic clearly.
- Functional Aggregation – Replaces manual loops with declarative computation pipelines.
- Stream Pipeline – Chains transformation and aggregation steps into a single readable flow.
- Numeric Analytics – Enables quantitative analysis over collection data for planning purposes.

### Key Requirements

- Reuse the list of Bogie objects.
- Create a stream using stream().
- Apply map(b -> b.capacity) to extract numeric values.
- Use reduce(0, Integer::sum) to calculate the total.
- Display the total seating capacity.

### Key Benefits

- Introduces aggregation logic in functional style.
- Provides real operational metrics for the train.
- Improves planning and utilization analysis.
- Replaces error-prone manual summation loops.
- Builds foundation for advanced analytics use cases.

### Test Case Examples:

**Stream Aggregation Behavior**
The Stream API should correctly aggregate seating capacities of all bogies using the reduce() operation to produce a single total value.

**Capacity Extraction Using map()**
The map() operation should correctly extract the capacity value from each Bogie object before performing the aggregation.

**Total Seat Calculation**
The reduce() method should correctly sum all capacity values to produce the total seating capacity of the train.

**Multiple Bogie Aggregation**
When multiple bogies exist in the list, the system should correctly compute the sum of all their seating capacities.

**Single Bogie Handling**
If the train contains only one bogie, the total seating capacity should match the capacity of that single bogie.

**Empty Collection Handling**
If the bogie list is empty, the reduce operation should return the identity value (0) without producing errors.

**Original Collection Integrity**
The original bogie list should remain unchanged after performing the stream aggregation operation.

**Numeric Aggregation Validation**
The aggregated result should correctly represent the mathematical sum of all bogie capacities in the collection.

### Test Case Examples:

`testReduce_TotalSeatCalculation()`
Verifies that the reduce operation correctly calculates the total seating capacity of all bogies.

Tests: The computed total equals the sum of all bogie capacities.

`testReduce_MultipleBogiesAggregation()`
Verifies that when multiple bogies exist, their capacities are correctly summed.

Tests: All bogie capacities contribute to the final total.

`testReduce_SingleBogieCapacity()`
Verifies behavior when only one bogie exists in the list.

Tests: The total seating capacity equals the capacity of the single bogie.

`testReduce_EmptyBogieList()`
Verifies that aggregation on an empty bogie list returns the default identity value.

Tests: The resulting total seating capacity is 0.

`testReduce_CorrectCapacityExtraction()`
Verifies that the map() operation correctly extracts capacity values from Bogie objects before reduction.

Tests: The capacities used in aggregation match the bogie data.

`testReduce_AllBogiesIncluded()`
Verifies that all bogies in the collection are included in the aggregation.

Tests: The resulting total reflects every bogie's capacity.

`testReduce_OriginalListUnchanged()`
Verifies that the original bogie list remains unchanged after performing the aggregation operation.

Tests: The original list size and contents remain the same after stream processing.

---

## UC11: Validate Train ID & Cargo Codes (Regex)

### Drawback of UC10 Approach

In UC10, the system successfully calculates total seating capacity.
However, all previous use cases assume that the input data is already valid and well-formed.

In real railway systems, user input can be:

- Incorrectly formatted.
- Inconsistent with business rules.
- Prone to human error.

For example:

- ✔ Valid Train ID: TRN-1234
- ❌ Invalid Train ID: TRAIN12, TRN12A, 1234-TRN

If such values are accepted blindly:

- ❌ Data integrity is broken.
- ❌ Downstream processing fails.
- ❌ Reports become unreliable.

To ensure correctness before processing, the system must validate input formats.
This leads us to Regular Expressions (Regex) using Pattern and Matcher.

### Goal

Validate Train ID and Cargo Code formats using Regular Expressions.

**Actor:** User

### Flow

1. The user enters the Train ID and Cargo Code.
2. System compiles a regex pattern.
3. Matcher checks input against the pattern.
4. If the format matches, input is accepted.
5. If not, validation fails, and an error message is shown.
6. Program continues.

### Key Concepts Used in UC11

- Regular Expressions (Regex) – A pattern language used to describe valid text formats, enabling the system to enforce structure rules such as TRN-1234.
- Pattern Class – Represents a compiled regular expression that can be reused to validate multiple inputs efficiently.
- Matcher Class – Applies a Pattern to a given input string and determines whether the input matches the required format.
- matches() Method – Verifies whether the entire input string conforms exactly to the regex pattern.
- Format Enforcement – Ensures that Train IDs and Cargo Codes follow strict business rules before being processed further.
- Data Integrity Validation – Prevents malformed data from entering the system and corrupting train operations.

### Key Requirements

- Define a regex pattern for Train ID such as `TRN-\d{4}`.
- Define a regex pattern for Cargo Code such as `PET-[A-Z]{2}`.
- Compile patterns using the Pattern class.
- Create Matcher objects for user input.
- Use matches() to validate input formats.
- Display whether the input is valid or invalid.

### Key Benefits

- Ensures correctness of user and system input.
- Protects downstream processing from invalid data.
- Introduces regex-based validation techniques.
- Teaches students format enforcement in enterprise applications.
- Builds foundation for robust input handling.

### Test Case Examples:

**Regex Validation Behavior**
The Regular Expression engine should correctly validate Train ID and Cargo Code formats using the defined regex patterns.

**Train ID Format Validation**
The Train ID should follow the format TRN-1234, where "TRN-" is fixed and the numeric part contains exactly four digits.

**Cargo Code Format Validation**
The Cargo Code should follow the format PET-AB, where "PET-" is fixed and the suffix contains exactly two uppercase letters.

**Valid Input Handling**
When Train ID and Cargo Code follow the correct formats, the system should validate them successfully.

**Invalid Input Detection**
When input values do not follow the required formats, the system should identify them as invalid.

**Exact Pattern Matching**
The validation should ensure that the entire input string matches the regex pattern using the matches() method.

**Case Sensitivity Validation**
Cargo codes should only accept uppercase alphabet characters as defined in the regex rule.

**Original Input Integrity**
Validation operations should not modify the original input values entered by the user.

### Test Case Examples:

`testRegex_ValidTrainID()`
Verifies that a Train ID following the correct format is accepted.
Tests: Train ID TRN-1234 returns a valid result.

`testRegex_InvalidTrainIDFormat()`
Verifies that incorrectly formatted Train IDs are rejected.
Tests: Inputs such as TRAIN12, TRN12A, or 1234-TRN are marked invalid.

`testRegex_ValidCargoCode()`
Verifies that a Cargo Code following the correct format is accepted.
Tests: Cargo Code PET-AB returns a valid result.

`testRegex_InvalidCargoCodeFormat()`
Verifies that incorrectly formatted Cargo Codes are rejected.
Tests: Inputs such as PET-ab, PET123, or AB-PET are marked invalid.

`testRegex_TrainIDDigitLengthValidation()`
Verifies that Train ID contains exactly four digits after the prefix.
Tests: TRN-123 and TRN-12345 are rejected.

`testRegex_CargoCodeUppercaseValidation()`
Verifies that Cargo Code accepts only uppercase alphabet characters.
Tests: Codes containing lowercase letters are rejected.

`testRegex_EmptyInputHandling()`
Verifies behavior when empty strings are provided as input.
Tests: Empty Train ID and Cargo Code return invalid validation results.

`testRegex_ExactPatternMatch()`
Verifies that the matches() method checks the entire input string rather than partial matches.
Tests: Strings containing extra characters beyond the pattern are rejected.

---

## UC12: Safety Compliance Check for Goods Bogies

### Drawback of UC11 Approach

In previous use cases, goods bogies were added, filtered, and processed without enforcing domain safety rules.
The system trusted that cargo assignments were always valid.

In real railway logistics, this is dangerous:

- Certain bogie shapes are designed only for specific cargo.
- Cylindrical bogies are meant for liquids like petroleum.
- Assigning wrong cargo can cause leaks, fire hazards, or derailment risks.

Without validation:

- ❌ Unsafe cargo may enter the system.
- ❌ Business rules are violated silently.
- ❌ The train formation becomes operationally risky.

For example:

A Cylindrical bogie carrying Coal is invalid,
but earlier logic would still allow it.

To ensure safety compliance, we must verify rules before proceeding.
This is where Streams with conditional logic help enforce business constraints declaratively.

### Goal

Encapsulate bogie rules using functional interfaces and apply them using lambda expressions.

**Actor:** User

### Flow

1. User prepares a list of goods bogies.
2. System converts the list into a stream.
3. allMatch() checks every bogie against safety rules.
4. Conditional logic verifies cylindrical bogie cargo.
5. If all checks pass, the train is marked safe.
6. Result is displayed to the user.
7. Program continues.

### Key Concepts Used in UC12

- Streams API – Provides a declarative way to process collections by transforming and validating data without manual loops.
- allMatch() Terminal Operation – Evaluates whether every element in the stream satisfies a given condition, ideal for safety compliance checks.
- Lambda Expressions – Express validation rules inline, making business logic readable and concise.
- Conditional Logic in Streams – Combines logical operators inside stream predicates to enforce domain-specific constraints.
- Short-Circuit Evaluation – Stops processing as soon as a rule fails, improving performance and safety validation speed.
- Business Rule Modeling – Converts real-world safety policies into executable Java logic.

### Key Requirements

- Create a collection of goods bogies with type and cargo fields.
- Convert the collection to a stream using stream().
- Use allMatch() to validate every bogie.
- Apply conditional logic:
  Cylindrical → only Petroleum allowed.
- Store the result in a boolean variable.
- Display whether the train is safety compliant.

### Key Benefits

- Enforces real-world safety constraints programmatically.
- Prevents unsafe cargo configurations early.
- Introduces stream-based validation patterns.
- Replaces manual loops with declarative rules.
- Improves reliability of train formation logic.

### Test Case Examples:

**Stream Safety Validation Behavior**
The system should validate safety compliance of goods bogies using the allMatch() stream operation and enforce the cargo safety rule.

**Cylindrical Bogie Cargo Rule**
Cylindrical bogies must carry only Petroleum cargo. If any cylindrical bogie carries a different cargo, the validation must fail.

**Valid Train Formation**
If all cylindrical bogies carry Petroleum and other bogie types carry any cargo, the train should be marked safe.

**Invalid Train Formation**
If even one cylindrical bogie carries cargo other than Petroleum, the train should be marked unsafe.

**Non-Cylindrical Bogie Flexibility**
Bogie types such as Open or Box should allow different cargo types without failing the safety rule.

**Empty Dataset Handling**
If no goods bogies exist, safety validation should return true, since no rule violations exist.

### Test Case Examples:

`testSafety_AllBogiesValid()`
Verifies that the train is marked safe when all cylindrical bogies carry Petroleum.
Tests: Validation result is true.

`testSafety_CylindricalWithInvalidCargo()`
Verifies that cylindrical bogies carrying cargo other than Petroleum fail validation.
Tests: Cylindrical bogie carrying Coal returns false.

`testSafety_NonCylindricalBogiesAllowed()`
Verifies that non-cylindrical bogies can carry any cargo without failing the rule.
Tests: Open or Box bogies with Coal or Grain return true.

`testSafety_MixedBogiesWithViolation()`
Verifies that if at least one cylindrical bogie violates the rule, the entire train becomes unsafe.
Tests: Validation result is false.

`testSafety_EmptyBogieList()`
Verifies behavior when no goods bogies exist.
Tests: Validation result returns true.

---

## UC13: Performance Comparison (Loops vs Streams)

### Drawback of UC12 Approach

In UC12, the system uses Java Streams to validate safety rules in a clean and declarative way.
While streams improve readability, many developers assume they are always faster than traditional loops.

In real systems, performance matters because:

- Trains may have thousands of bogies in data sets.
- Validation and filtering may run frequently.
- Inefficient logic can slow down operations.

Without measurement:

- ❌ Developers guess performance instead of proving it.
- ❌ Optimization decisions become unreliable.
- ❌ The system may choose elegance over efficiency blindly.

For example:

A stream pipeline looks modern,
but a simple loop might be faster in some scenarios.

To make informed choices, we must measure execution time, not assume it.
This introduces performance benchmarking using System.nanoTime().

### Goal

Compare performance of loop-based logic versus stream-based logic using time measurement.

**Actor:** User

### Flow

1. User prepares a collection of bogies.
2. System records start time using System.nanoTime().
3. Filtering is performed using a loop or stream.
4. System records end time.
5. Elapsed time is calculated.
6. Execution time is displayed.
7. Program continues.

### Key Concepts Used in UC13

- System.nanoTime() – Provides high-resolution time measurement used for benchmarking small blocks of code accurately.
- Performance Benchmarking – Technique to evaluate how long a specific operation takes to execute.
- Loop-Based Processing – Traditional iteration using for or enhanced for loops for filtering logic.
- Stream-Based Processing – Declarative iteration using Stream API pipelines such as filter() and collect().
- Micro-Measurement Awareness – Teaches that small code sections require precise timing instead of coarse clocks like milliseconds.
- Evidence-Driven Optimization – Encourages decisions based on measured results rather than intuition.

### Key Requirements

- Create a collection of bogies for testing.
- Capture start time using System.nanoTime().
- Execute loop-based filtering or stream-based filtering.
- Capture end time using System.nanoTime().
- Compute elapsed time using (end - start).
- Print the execution duration.

### Key Benefits

- Introduces performance awareness to students.
- Demonstrates practical benchmarking techniques.
- Compares imperative and declarative styles.
- Avoids premature optimization assumptions.
- Builds mindset of measurement-driven development.

### Test Case Examples:

**Loop-Based Filtering Behavior**
The system should filter bogies using traditional loop iteration and return bogies with capacity greater than 60.

**Stream-Based Filtering Behavior**
The system should filter bogies using Java Streams and return bogies with capacity greater than 60.

**Result Consistency Between Approaches**
Both loop-based filtering and stream-based filtering should produce identical results for the same dataset.

**Execution Time Measurement**
The system should correctly record start and end timestamps using System.nanoTime() and compute elapsed execution time.

**Large Dataset Benchmarking**
The performance comparison should work correctly even when a large dataset of bogies is processed.

### Test Case Examples:

`testLoopFilteringLogic()`
Verifies that loop-based filtering correctly returns bogies with capacity greater than 60.
Tests: Bogies with capacity ≤ 60 are excluded.

`testStreamFilteringLogic()`
Verifies that stream-based filtering correctly returns bogies with capacity greater than 60.
Tests: Bogies with capacity ≤ 60 are excluded.

`testLoopAndStreamResultsMatch()`
Verifies that both filtering methods produce the same number of filtered bogies.
Tests: Result sizes are equal.

`testExecutionTimeMeasurement()`
Verifies that execution time is calculated using System.nanoTime() and produces a positive value.
Tests: Elapsed time greater than zero.

`testLargeDatasetProcessing()`
Verifies that the filtering logic works correctly when processing a large dataset.
Tests: Filtering completes and returns expected results.

---

## UC14: Handle Invalid Bogie Capacity (Custom Exception)

### Drawback of UC13 Approach

In UC13, the system focuses on performance comparison, but it assumes all data is already valid.
In real railway systems, invalid input can easily enter the system, such as:

- Negative seat capacity.
- Zero capacity bogies.
- Corrupted configuration values.

If such values are allowed:

- ❌ Passenger allocation becomes meaningless.
- ❌ Safety and reporting break down.
- ❌ Bugs propagate silently through later use cases.

Without validation:

The train consist may contain bogies that can never carry passengers.

Instead of allowing bad data and fixing it later, the system should fail fast at the moment of creation.
This leads to custom exception handling.

### Goal

Prevent invalid passenger bogies from being added to the train by enforcing capacity rules using a custom exception.

**Actor:** User

### Flow

1. User attempts to create a passenger bogie.
2. System validates the capacity value.
3. If capacity ≤ 0, a custom exception is thrown.
4. If capacity is valid, the bogie is created successfully
5. System continues execution safely.

### Key Concepts Used in UC14

- Custom Exception – A user-defined exception class that represents domain-specific errors such as invalid bogie capacity.
- Exception Inheritance – Creating a new exception by extending Exception to represent checked exceptions.
- throw Keyword – Used to explicitly raise an exception when business rules are violated.
- throws Declaration – Declares that a method or constructor may pass an exception to the caller.
- Fail-Fast Validation – Detects errors early and stops incorrect object creation.
- Business Rule Enforcement – Encapsulates railway constraints directly into object construction logic.

### Key Requirements

- Create a custom exception class InvalidCapacityException.
- Validate capacity inside the passenger bogie constructor.
- Throw the exception when capacity is less than or equal to zero.
- Declare the constructor with throws InvalidCapacityException.
- Ensure invalid bogies are never added to the train consist.

### Key Benefits

- Protects the system from corrupted input.
- Encapsulates validation inside domain objects.
- Introduces checked exceptions clearly.
- Encourages defensive programming.
- Prevents downstream failures in later use cases.

### Test Case Examples:

**Custom Exception Validation Behavior**
The system should validate passenger bogie capacity during object creation and throw a custom exception when the value violates defined business rules.

**Valid Capacity Handling**
When a passenger bogie is created with a valid seating capacity greater than zero, the bogie object should be created successfully.

**Negative Capacity Detection**
If a passenger bogie is created with a negative capacity value, the system should throw an InvalidCapacityException.

**Zero Capacity Detection**
If the capacity value is zero, the system should treat it as invalid and throw an exception.

**Exception Message Validation**
The exception message returned should clearly indicate that the capacity must be greater than zero.

**Object Integrity Validation**
Valid bogie objects should retain the correct type and capacity values after successful creation.

### Test Case Examples:

`testException_ValidCapacityCreation()`
Verifies that a passenger bogie with valid capacity is created successfully.
Tests: Bogie with capacity greater than zero is instantiated without exception.

`testException_NegativeCapacityThrowsException()`
Verifies that a negative capacity value triggers the custom exception.
Tests: Capacity value -10 throws InvalidCapacityException.

`testException_ZeroCapacityThrowsException()`
Verifies that zero capacity is treated as invalid input.
Tests: Capacity value 0 throws InvalidCapacityException.

`testException_ExceptionMessageValidation()`
Verifies that the correct exception message is returned when invalid capacity is detected.
Tests: Message equals "Capacity must be greater than zero".

`testException_ObjectIntegrityAfterCreation()`
Verifies that valid bogie objects store correct type and capacity values after creation.
Tests: Bogie properties match constructor parameters.

`testException_MultipleValidBogiesCreation()`
Verifies that multiple valid bogies can be created without triggering exceptions.
Tests: Multiple objects created successfully.

---

## UC15: Safe Cargo Assignment Using try-catch-finally

### Drawback of UC14 Approach

In UC14, validation happens during object creation and stops execution using checked exceptions.
However, not all problems occur at construction time.

In a running railway system:

- Cargo may be assigned dynamically.
- Operators may choose unsafe combinations.
- Runtime conditions may violate safety policies.

For example:

Assigning petroleum to a rectangular bogie is unsafe, but the system might attempt it while running.

If runtime exceptions are not handled:

- ❌ The application may crash unexpectedly.
- ❌ Cleanup or logging may never happen.
- ❌ The user gets no controlled feedback.

So beyond throwing exceptions, the system must also catch and manage them safely using structured handling with:

- ✔ try
- ✔ catch
- ✔ finally

### Goal

Safely handle unsafe cargo assignments without crashing the Train Consist Management App.

**Actor:** User

### Flow

1. User attempts to assign cargo to a goods bogie.
2. System checks shape and cargo compatibility.
3. If unsafe, an exception is thrown.
4. Exception is caught in the catch block.
5. An error message is displayed.
6. finally block executes cleanup or logging.
7. Program continues safely.

### Key Concepts Used in UC15

- try-catch-finally – Structured blocks used to detect, handle, and finalize exception-prone logic.
- Runtime Exception – An unchecked exception raised during program execution rather than compile time.
- Custom Runtime Exception – Domain-specific exception for unsafe cargo assignments.
- throw Keyword – Used to signal unsafe operational conditions.
- Graceful Failure Handling – Prevents application crashes while informing the user properly.
- finally Block – Executes mandatory logic such as logging or cleanup whether an exception occurs or not.

### Key Requirements

- Create a custom runtime exception CargoSafetyException.
- Validate cargo and shape compatibility before assignment.
- Throw exception when petroleum is assigned to a rectangular bogie.
- Catch the exception inside the assignment logic.
- Use finally block for completion logging.
- Ensure the application continues after failure.

### Key Benefits

- Improves runtime safety of cargo operations.
- Demonstrates checked vs unchecked exception usage.
- Teaches structured error handling.
- Ensures system stability during failures.
- Encourages defensive operational coding.

### Test Case Examples:

**Safe Cargo Assignment Behavior**
The system should successfully assign cargo when the cargo and bogie shape combination is valid.

**Unsafe Cargo Detection**
If petroleum is assigned to a rectangular bogie, the system should detect the unsafe combination and raise a CargoSafetyException.

**Exception Handling Behavior**
When an unsafe cargo assignment occurs, the system should catch the exception and display an appropriate error message.

**Program Continuation After Exception**
The system should continue execution after handling the exception without crashing the application.

**Finally Block Execution**
The finally block should always execute regardless of whether the cargo assignment was successful or failed.

### Test Case Examples:

`testCargo_SafeAssignment()`
Verifies that safe cargo assignments are processed successfully.
Tests: Cylindrical bogie assigned Petroleum cargo without exception.

`testCargo_UnsafeAssignmentHandled()`
Verifies that assigning petroleum to a rectangular bogie triggers safety validation.
Tests: CargoSafetyException is raised and handled.

`testCargo_CargoNotAssignedAfterFailure()`
Verifies that cargo is not assigned when an unsafe combination occurs.
Tests: Rectangular bogie does not store Petroleum cargo.

`testCargo_ProgramContinuesAfterException()`
Verifies that the application continues execution after exception handling.
Tests: Multiple cargo assignments proceed without terminating the program.

`testCargo_FinallyBlockExecution()`
Verifies that the finally block executes regardless of assignment success or failure.
Tests: Validation completion message executes.

---

## UC16: Sort Passenger Bogies by Capacity (Bubble Sort – Algorithm Intro)

### USE CASE: Manual Sorting Without Collections.sort()

### Drawback of UC15 Approach

In UC15, the system safely assigns cargo, but it does not address how data is organized for reporting or allocation.
Earlier UCs used built-in tools like streams and comparators to sort data.

However:

- Students may not understand how sorting actually works internally.
- Library methods hide algorithmic logic.
- Without fundamentals, optimization and debugging become harder.

For training purposes, the railway system should demonstrate manual sorting logic before using high-level APIs.

That is why UC16 introduces Bubble Sort, a simple comparison-based sorting algorithm.

### Goal

Sort passenger bogie capacities using a basic algorithm (Bubble Sort) instead of library methods.

**Actor:** User

### Flow

1. User provides passenger bogie capacities.
2. System iterates through the array.
3. Adjacent values are compared.
4. If out of order, values are swapped.
5. Multiple passes continue until sorted.
6. Sorted result is displayed.
7. Program continues.

### Key Concepts Used in UC16

- Bubble Sort Algorithm – A simple comparison-based sorting technique that repeatedly swaps adjacent elements if they are in the wrong order.
- Array Manipulation – Direct access and modification of array elements using indexes.
- Nested Loop Processing – Uses two loops to perform multiple passes over the dataset.
- Swapping Logic – Temporarily stores values to exchange positions safely.
- Algorithmic Thinking – Teaches how high-level sorting is built from low-level steps.
- Time Complexity Awareness – Demonstrates O(n²) behavior for educational understanding.

### Key Requirements

- Create an array of passenger bogie capacities.
- Use nested loops to compare adjacent values.
- Swap values when left element is greater than right element.
- Repeat passes until the array is sorted.
- Display the sorted capacities.
- Avoid using Arrays.sort() or Collections.sort().

### Key Benefits

- Builds foundation for understanding sorting internals.
- Bridges gap between theory and implementation.
- Improves problem-solving skills.
- Prepares students for optimized sorting later.
- Encourages algorithm-level reasoning.

### Test Case Examples:

**Basic Sorting Behavior**
The system should correctly sort passenger bogie capacities in ascending order using the Bubble Sort algorithm.

**Unsorted Array Handling**
When the array contains unsorted values, the algorithm should rearrange elements in ascending order after performing comparison and swapping operations.

**Already Sorted Array**
If the array is already sorted, the algorithm should preserve the existing order without altering values.

**Duplicate Capacity Handling**
If multiple bogies have identical capacities, the sorting algorithm should retain all values and still produce a correctly ordered array.

**Single Element Array Handling**
If the array contains only one element, the sorting logic should leave the array unchanged.

### Test Case Examples:

`testSort_BasicSorting()`
Verifies that the Bubble Sort algorithm correctly sorts a typical unsorted array.
Tests: Array {72, 56, 24, 70, 60} becomes {24, 56, 60, 70, 72}.

`testSort_AlreadySortedArray()`
Verifies that an already sorted array remains unchanged after sorting.
Tests: {24, 56, 60, 70, 72} remains {24, 56, 60, 70, 72}.

`testSort_DuplicateValues()`
Verifies that duplicate capacities are handled correctly during sorting.
Tests: {72, 56, 56, 24} becomes {24, 56, 56, 72}.

`testSort_SingleElementArray()`
Verifies that sorting a single element array does not modify the array.
Tests: {50} remains {50}.

`testSort_AllEqualValues()`
Verifies that arrays containing identical values remain unchanged.
Tests: {40, 40, 40} remains {40, 40, 40}.

---

## UC17: Sort Bogie Names Using Arrays.sort()

### Drawback of UC16 Approach

In UC16, sorting was performed manually using Bubble Sort.
While useful for learning, Bubble Sort has limitations:

- It is inefficient for large data sets.
- Time complexity is O(n²).
- Real systems should not rely on manual algorithms for production.

In railway reporting and dashboards:

- Bogie names must be sorted frequently.
- Output must be fast and reliable.
- Code should be simple and maintainable.

Instead of reinventing sorting logic, Java provides highly optimized built-in algorithms.

That is why UC17 introduces Arrays.sort().

### Goal

Sort bogie type names alphabetically using Java’s built-in Arrays.sort() method.

**Actor:** User

### Flow

1. User provides bogie type names.
2. System calls Arrays.sort() on the array.
3. Java internally sorts the values.
4. Sorted bogie names are displayed.
5. Program continues.

### Key Concepts Used in UC17

- Arrays.sort() – A built-in Java utility method that sorts arrays using optimized dual-pivot quicksort or TimSort depending on type.
- Natural Ordering – Uses default comparison rules such as alphabetical order for strings.
- Time Complexity Awareness – Demonstrates efficient O(n log n) sorting compared to manual O(n²) algorithms.
- Library Optimization – Shows why standard libraries should be preferred over custom logic.
- Readable Code Design – Sorting becomes concise and expressive instead of verbose.
- Separation of Algorithm and Usage – Developers focus on what to sort, not how to sort internally.

### Key Requirements

- Create an array of bogie type names.
- Use Arrays.sort() to sort the array.
- Do not implement manual swap logic.
- Print the sorted result using Arrays.toString().
- Ensure output is alphabetical.

### Key Benefits

- Improves performance over manual sorting.
- Keeps code clean and maintainable.
- Introduces standard library usage.
- Builds confidence in Java utilities.
- Bridges algorithm learning with production practices.

### Test Case Examples:

**Basic Alphabetical Sorting**
The system should correctly sort bogie type names alphabetically using Arrays.sort().

**Unsorted Input Handling**
When the array contains bogie names in random order, the system should rearrange them in alphabetical order.

**Already Sorted Array**
If the bogie names are already in alphabetical order, the sorting operation should preserve the existing order.

**Duplicate Bogie Names**
If duplicate bogie names exist, the sorting operation should retain duplicates and position them correctly within the sorted order.

**Single Element Array Handling**
If the array contains only one bogie name, the sorting operation should leave the array unchanged.

### Test Case Examples:

`testSort_BasicAlphabeticalSorting()`
Verifies that bogie names are sorted alphabetically using Arrays.sort().
Tests: {"Sleeper","AC Chair","First Class","General","Luxury"} becomes {"AC Chair","First Class","General","Luxury","Sleeper"}.

`testSort_UnsortedInput()`
Verifies that an unsorted list of bogie names is rearranged into correct alphabetical order.
Tests: {"Luxury","General","Sleeper","AC Chair"} becomes {"AC Chair","General","Luxury","Sleeper"}.

`testSort_AlreadySortedArray()`
Verifies that an already sorted bogie name array remains unchanged after sorting.
Tests: {"AC Chair","First Class","General"} remains {"AC Chair","First Class","General"}.

`testSort_DuplicateBogieNames()`
Verifies that duplicate bogie names are retained and correctly ordered after sorting.
Tests: {"Sleeper","AC Chair","Sleeper","General"} becomes {"AC Chair","General","Sleeper","Sleeper"}.

`testSort_SingleElementArray()`
Verifies that sorting a single element array does not change the array contents.
Tests: {"Sleeper"} remains {"Sleeper"}.

---

## UC18: Linear Search for Bogie ID (Array-Based Searching)

### Drawback of UC17 Approach

In UC17, bogie names were sorted for reporting, but the system still lacks a way to locate a specific bogie by ID in the consist.

In real railway operations:

- Operators search bogies for inspection.
- Maintenance teams locate damaged coaches.
- Systems must retrieve a bogie quickly.

If no search logic exists:

- ❌ The system can only display all data.
- ❌ It cannot pinpoint a specific bogie.
- ❌ Manual scanning becomes necessary.

Before optimizing, the system must first support basic searching, even when data is unsorted.
That is why UC18 introduces Linear Search.

### Goal

Search and identify a specific bogie ID from an unsorted list using Linear Search.

**Actor:** User

### Flow

1. User provides a list of bogie IDs.
2. User provides a search key.
3. System traverses the array sequentially.
4. Each element is compared with the search key.
5. If match found, search stops.
6. Result is displayed.
7. Program continues.

### Key Concepts Used in UC18

- Linear Search – A simple searching technique that checks each element one by one until a match is found.
- Sequential Traversal – Visits elements in order from start to end.
- Equality Comparison – Uses equals() to compare string IDs safely.
- Early Termination – Stops searching immediately once a match is found.
- Unsorted Data Handling – Works correctly even when data is not ordered.
- Time Complexity Awareness – Demonstrates O(n) performance characteristics.

### Key Requirements

- Create an array of bogie IDs.
- Accept a bogie ID to search.
- Traverse the array using a loop.
- Compare each ID using equals().
- Stop when a match is found.
- Print whether the bogie exists.

### Key Benefits

- Works on any data ordering.
- Simple and reliable search logic.
- Introduces searching fundamentals.
- Prepares for optimized search in UC19.
- Builds understanding of traversal logic.

### Test Case Examples:

**Basic Search Behavior**
The system should correctly identify whether a given bogie ID exists in the list using Linear Search.

**Search Match Found**
If the search key matches an element in the array, the system should stop searching and return a successful result.

**Search Match Not Found**
If the search key does not exist in the array, the system should traverse the entire list and return a not-found result.

**First Element Match**
If the search key matches the first element of the array, the search should terminate immediately.

**Last Element Match**
If the search key matches the last element of the array, the search should traverse the list until the final element and then return success.

### Test Case Examples

`testSearch_BogieFound()`
Verifies that the system successfully identifies an existing bogie ID.
Tests: Searching "BG309" in {"BG101","BG205","BG309","BG412","BG550"} returns true.

`testSearch_BogieNotFound()`
Verifies that the system returns a negative result when the bogie ID does not exist.
Tests: Searching "BG999" in {"BG101","BG205","BG309","BG412","BG550"} returns false.

`testSearch_FirstElementMatch()`
Verifies that the search correctly detects a match at the first position.
Tests: Searching "BG101" in {"BG101","BG205","BG309","BG412","BG550"} returns true.

`testSearch_LastElementMatch()`
Verifies that the search correctly detects a match at the last position.
Tests: Searching "BG550" in {"BG101","BG205","BG309","BG412","BG550"} returns true.

`testSearch_SingleElementArray()`
Verifies that the search works correctly when only one bogie ID exists.
Tests: Searching "BG101" in {"BG101"} returns true.

---

## UC19: Binary Search for Bogie ID (Optimized Searching)

### Drawback of UC18 Approach

In UC18, the system used Linear Search.
While simple and reliable, Linear Search has limitations:

- It checks elements one by one.
- Time complexity is O(n).
- Performance degrades with large data sets.

In a real railway system:

- Thousands of bogies may be stored.
- Searches happen frequently.
- Slow lookups affect operational speed.

Once bogie IDs are sorted, the system can search smarter instead of harder.
This introduces Binary Search, a divide-and-conquer strategy.

### Goal

Find a bogie ID efficiently using binary search on sorted data.

**Actor:** User

### Flow

1. User provides sorted bogie IDs.
2. User provides a search key.
3. System initializes low and high indexes.
4. System finds the middle index.
5. Key is compared with middle value.
6. Search range is halved.
7. Steps repeat until found or exhausted.
8. Result is displayed.
9. Program continues.

### Key Concepts Used in UC19

- Binary Search – An optimized searching technique that repeatedly divides the search range in half.
- Divide-and-Conquer Strategy – Breaks the problem into smaller parts each iteration.
- Sorted Data Precondition – Binary search only works correctly on ordered data.
- Index-Based Traversal – Uses low, high, and mid positions for navigation.
- String Comparison – Uses compareTo() for lexicographic ordering checks.
- Time Complexity Awareness – Demonstrates O(log n) efficiency compared to O(n).

### Key Requirements

- Ensure bogie IDs are sorted before searching.
- Initialize low and high indexes.
- Compute mid index correctly.
- Compare key with mid element using compareTo().
- Adjust search range accordingly.
- Stop when found or when range is exhausted.
- Display the result.

### Key Benefits

- Improves search performance drastically.
- Introduces algorithmic optimization concepts.
- Shows importance of preconditions.
- Builds efficient lookup capability.
- Complements UC18 with an advanced technique.

### Test Case Examples:

**Binary Search Behavior**

The system should efficiently locate a bogie ID using Binary Search on a sorted array.

**Search Match Found**

If the search key matches the middle element or becomes the middle during iterations, the system should return a successful result.

**Search Match Not Found**

If the search key does not exist, the system should repeatedly divide the search range until exhausted and return a not-found result.

**First Element Match**

If the search key matches the first element, the algorithm should narrow down to the leftmost position and return success.

**Last Element Match**

If the search key matches the last element, the algorithm should narrow down to the rightmost position and return success.

**Single Element Handling**

If only one element exists, the system should correctly compare and return the result.

**Empty Array Handling**

If the array is empty, the system should safely return a not-found result without errors.

**Unsorted Input Handling**

If input is not sorted, the system should sort the data before applying Binary Search.

### Test Case Examples

`testBinarySearch_BogieFound()`

Verifies that the system successfully identifies an existing bogie ID.
Tests: Searching "BG309" in {"BG101","BG205","BG309","BG412","BG550"} returns true.

`testBinarySearch_BogieNotFound()`

Verifies that the system returns a negative result when the bogie ID does not exist.
Tests: Searching "BG999" in {"BG101","BG205","BG309","BG412","BG550"} returns false.

`testBinarySearch_FirstElementMatch()`

Verifies that the search correctly detects a match at the first position.
Tests: Searching "BG101" in {"BG101","BG205","BG309","BG412","BG550"} returns true.

`testBinarySearch_LastElementMatch()`

Verifies that the search correctly detects a match at the last position.
Tests: Searching "BG550" in {"BG101","BG205","BG309","BG412","BG550"} returns true.

`testBinarySearch_SingleElementArray()`

Verifies that the search works correctly when only one bogie ID exists.
Tests: Searching "BG101" in {"BG101"} returns true.

`testBinarySearch_EmptyArray()`

Verifies that the system safely handles an empty bogie list.
Tests: Searching "BG101" in {} returns false.

`testBinarySearch_UnsortedInputHandled()`

Verifies that unsorted input is sorted before applying Binary Search.
Tests: Searching "BG205" in {"BG309","BG101","BG550","BG205","BG412"} returns true.

---

## UC20: Exception Handling During Search Operations

### Drawback of UC19 Approach

In earlier use cases, searching logic assumed that bogies already exist in the train formation.

However, in real systems:

- Users may try to search before adding any bogies.
- Empty data structures lead to meaningless searches.
- Processing should stop early instead of running invalid logic.

Without validation, the system might:

- Waste computation.
- Produce misleading output.
- Cause runtime errors later in the flow.

So the system must defend itself before searching.

This introduces the idea of fail-fast behavior using exceptions.

### Goal

Prevent search operations on an empty train by throwing an exception early.

**Actor:** User

### Flow

1. User triggers a search operation.
2. System checks whether the bogie collection is empty.
3. If no bogies are available, the system throws an IllegalStateException.
4. The operation stops immediately.
5. User receives a meaningful error message.

### Key Concepts Used in UC20

- Defensive Programming – A coding approach where the system validates conditions before performing operations to avoid invalid execution paths.
- IllegalStateException – A runtime exception used when a method is invoked at an inappropriate time or state, such as searching when no data exists.
- Fail-Fast Principle – The idea of stopping execution as soon as an invalid condition is detected instead of letting the program continue incorrectly.
- State Validation – Ensures the train has bogies before attempting any search logic.
- Runtime Exception Handling – Demonstrates how Java handles unchecked exceptions during execution without forcing callers to catch them.

### Key Requirements

- Check whether the bogie collection is empty before searching.
- Use a conditional validation step.
- Throw IllegalStateException if no bogies exist.
- Provide a meaningful message to the user.
- Prevent further execution of the search logic.

### Key Benefits

- Prevents invalid operations early.
- Improves system reliability.
- Makes error handling explicit and readable.
- Introduces real-world defensive coding practices.
- Teaches students when and why to throw runtime exceptions.

### Test Case Examples:

**State Validation Behavior**

The system should validate whether bogie data exists before performing any search operation.

**Exception When Empty Data**

If the bogie collection is empty, the system should immediately throw an IllegalStateException.

**Search Allowed When Data Exists**

If bogies are present, the system should proceed with the search operation normally.

**Search Match Found After Validation**

If validation passes and the search key exists, the system should return a successful result.

**Search Match Not Found After Validation**

If validation passes but the search key does not exist, the system should return a not-found result.

### Test Case Examples

`testSearch_ThrowsExceptionWhenEmpty()`

Verifies that the system throws an exception when attempting to search an empty bogie array.
Tests: Searching "BG101" in {} throws IllegalStateException.

`testSearch_AllowsSearchWhenDataExists()`

Verifies that the system allows search execution when bogie data is present.
Tests: Searching "BG101" in {"BG101","BG205"} executes without exception.

`testSearch_BogieFoundAfterValidation()`

Verifies that a bogie is correctly found after passing validation.
Tests: Searching "BG205" in {"BG101","BG205","BG309"} returns true.

`testSearch_BogieNotFoundAfterValidation()`

Verifies that the system correctly returns false when bogie is not found.
Tests: Searching "BG999" in {"BG101","BG205","BG309"} returns false.

`testSearch_SingleElementValidCase()`

Verifies correct behavior when only one bogie exists.
Tests: Searching "BG101" in {"BG101"} returns true.
