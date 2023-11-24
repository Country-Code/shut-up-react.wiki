##  Add types in actionTypes constants
* add new types for new action
example : export const USER_LOGIN_REQUEST = 'USER_LOGIN_REQUEST'
## Add reducer
* add a new reducer to update the global state : 
* example : 
> ```export const loginReducer = (state, action) => {
>    export const loginReducer = (state, action) => {
>        based on action type we do something 
>    }
## Add action
* add a new action to dispatch reducers
* example: 
* export const loginAction = (params) => {
  return {
      type: 'type'
based on action type we do something 
}`
## Add action
* add a new action to dispatch reducers
* example: 
* export const loginAction = (params) => {
  return {
      type: 'type'
      payload: 'data' 
  }
}


## Add reducer at the store
add new reducer to the store inside combineReducers 

## source 
https://medium.com/@usamaijaz912/redux-thunk-real-examples-for-better-understanding-ed66ab732ac6

