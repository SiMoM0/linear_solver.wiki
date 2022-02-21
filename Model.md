The Model class represent a LP problem or an ILP problem in tableau form.

A Model is created in the following way:

    model = Model(tableau, basic_var, integer)

### Parameters
* **tableau**: a numpy array representing the tableau on which perform the operations
* **basic_var**: a python list containing integer values corresponing to the initial basic variables
* **integer**: a boolean value for integer solution (0 for LP, 1 for ILP)