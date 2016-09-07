There are some common types of constraints that data dictionary employs to describe data. These data dictionary constraints are transformed into constraints of the *archetype*. An archetype is a set of constraints on a Reference Model (RM) class.  Following are some of the common constraint types and how they are represented in ADL and AML.

__Simple Constraint__

A Simple constraint could be just plain definition of a variable along with its type. For example an *identifier of a subject* can be represented simply by just employing the RM Class *IDENTIFIER*.

> ![Simple Constraint ADL](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/SimpleConstraint_ADL.png)

and in AML same constraint is represented in a UML diagram:


> ![Simple Constraint AML](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/SimpleConstraintAML.png)

__Variable Value/Range Constraint__

A variable can be defined to have encoded values or values that fall in a particular value range.

> ![Variable Range Constraint ADL](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/VariableRangeADL.png)

and in AML - a similar example (different from the ADL example above) for Patient Age with a range [33..99]:


> ![Variable Range Constraint AML](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/VariableRangeAML.png)

__Value Set Constraint__

The values of a variable can come from encoded set (Value Set) of values (permissible values).

> ![Value-Set Constraint ADL](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/ValueSetADL.png)

and in AML - a similar example (different from the ADL example above) for Patient Age with a range [33..99]:


> ![Value-Set Constraint AML](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/ValueSetAML.png)
