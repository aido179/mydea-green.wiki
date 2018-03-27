# Definitions
A list of terms to be used throughout documentation. Words in this document in bold are defined in this document. 

**Contents:**
1. [Work Flow Definitions](#work-flow-definitions)
2. [Product Definitions](#product-definitions)

## Work Flow Definitions
The following definitions cover concepts related to planning and building the product. This is mostly standard Agile.
### Product Owner
The person responsible for maintaining the **Product Backlog** and **Sprint Backlog**.
### Product Backlog
A list of high-level **features** to be implemented in the product at some point in the future. 
Product Backlog features do not need **tasks**.
### Sprint Backlog
A list of high-level **features** and low-level **tasks** to be completed within the current sprint.
Sprint Backlog features must contain **tasks**.
### Feature
A specific functional aspect of the product.
Must have a priority.
Must contain a **User Story**.
May be made up of **tasks**. 

###User Story
A story that describes the use-case of a **feature**.
> As a ___ I want to ____ .

### Task
A task is a piece of work that is to be completed. Tasks work towards **features**, and **features** are implemented through tasks. A task should have:
* A title
* A Description
* A description of tests in plain english.
* An estimate duration.
### Task Owner
A person who is responsible for completing the **task**.
The task owner is responsible for:
* Ensuring the implementation matches the description.
* Ensuring the tests are implemented and run successfully.
* Ensuring the task is marked as **Blocked** if it cannot be implemented right now.
* Ensuring the task is reviewed by somebody else.
* Ensuring the task is **Done**

### In progress
A **task** is in progress when a person is assigned to the **task** and they have begun work on it. 
### Blocked
A *task** is blocked if it was **in progress**, but progress had to stop for some other requirement.
### Pending Review
A **task** is pending review if:
* The implementation matches the description.
* Tests have been written and run successfully.
* Nobody has reviewed the work done.
### Done
A **task** is done if:
* The implementation matches the description.
* The **task** is not **blocked**.
* Tests have been written and run successfully.
* Somebody other than the **task owner** has reviewed the work. 


## Product Definitions
Parts or features of the product, official terminology.