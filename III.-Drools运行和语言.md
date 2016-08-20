# 5. Hybrid Reasoning
## 5.1. Artificial Intelligence
### 5.1.1. A Little History
### 5.1.2. Knowledge Representation and Reasoning
### 5.1.3. Rule Engines and Production Rule Systems (PRS)
### 5.1.4. Hybrid Reasoning Systems (HRS)
### 5.1.5. Expert Systems
### 5.1.6. Recommended Reading
## 5.2. Rete Algorithm
## 5.3. ReteOO Algorithm
## 5.4. PHREAK Algorithm
# 6. User Guide
## 6.1. The Basics
### 6.1.1. Stateless Knowledge Session
### 6.1.2. Stateful Knowledge Session
### 6.1.3. Methods versus Rules
### 6.1.4. Cross Products
## 6.2. Execution Control
### 6.2.1. Agenda
### 6.2.2. Rule Matches and Conflict Sets.
## 6.3. Inference
### 6.3.1. Bus Pass Example
## 6.4. Truth Maintenance with Logical Objects
### 6.4.1. Overview
## 6.5. Decision Tables in Spreadsheets
### 6.5.1. When to Use Decision Tables
### 6.5.2. Overview
### 6.5.3. How Decision Tables Work
### 6.5.4. Spreadsheet Syntax
### 6.5.5. Creating and integrating Spreadsheet based Decision Tables
### 6.5.6. Managing Business Rules in Decision Tables
### 6.5.7. Rule Templates
## 6.6. Logging
# 7. Running
## 7.1. KieRuntime
### 7.1.1. EntryPoint
### 7.1.2. RuleRuntime
### 7.1.3. StatefulRuleSession
## 7.2. Agenda
### 7.2.1. Conflict Resolution
### 7.2.2. AgendaGroup
### 7.2.3. ActivationGroup
### 7.2.4. RuleFlowGroup
## 7.3. Event Model
## 7.4. StatelessKieSession
### 7.4.1. Sequential Mode
## 7.5. Propagation modes
## 7.6. Commands and the CommandExecutor
# 8. Rule Language Reference
## 8.1. Overview
### 8.1.1. A rule file
### 8.1.2. What makes a rule
## 8.2. Keywords
## 8.3. Comments
### 8.3.1. Single line comment
### 8.3.2. Multi-line comment
## 8.4. Error Messages
### 8.4.1. Message format
### 8.4.2. Error Messages Description
### 8.4.3. Other Messages
## 8.5. Package
### 8.5.1. import
### 8.5.2. global
## 8.6. Function
## 8.7. Type Declaration
### 8.7.1. Declaring New Types
### 8.7.2. Declaring Metadata
### 8.7.3. Declaring Metadata for Existing Types
### 8.7.4. Parametrized constructors for declared types
### 8.7.5. Non Typesafe Classes
### 8.7.6. Accessing Declared Types from the Application Code
### 8.7.7. Type Declaration 'extends'
### 8.7.8. Traits
## 8.8. Rule
### 8.8.1. Rule Attributes
### 8.8.2. Timers and Calendars
### 8.8.3. Left Hand Side (when) syntax
### 8.8.4. The Right Hand Side (then)
### 8.8.5. Conditional named consequences
### 8.8.6. A Note on Auto-boxing and Primitive Types
## 8.9. Query
## 8.10. Domain Specific Languages
### 8.10.1. When to Use a DSL
### 8.10.2. DSL Basics
### 8.10.3. Adding Constraints to Facts
### 8.10.4. Developing a DSL
### 8.10.5. DSL and DSLR Reference
# 9. Complex Event Processing
## 9.1. Complex Event Processing
## 9.2. Drools Fusion
## 9.3. Event Semantics
## 9.4. Event Processing Modes
### 9.4.1. Cloud Mode
### 9.4.2. Stream Mode
## 9.5. Session Clock
### 9.5.1. Available Clock Implementations
## 9.6. Sliding Windows
### 9.6.1. Sliding Time Windows
### 9.6.2. Sliding Length Windows
### 9.6.3. Window Declaration
## 9.7. Streams Support
### 9.7.1. Declaring and Using Entry Points
## 9.8. Memory Management for Events
### 9.8.1. Explicit expiration offset
### 9.8.2. Inferred expiration offset
## 9.9. Temporal Reasoning
### 9.9.1. Temporal Operators
# 10. Experimental Features
## 10.1. Declarative Agenda
## 10.2. Browsing graphs of objects with OOPath
### 10.2.1. Reactive and Non-Reactive OOPath