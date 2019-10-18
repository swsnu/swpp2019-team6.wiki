

## Frontend Components

### Containers

1. Login
    - `username`
      - User id that a user entered.
    - `password`
      - User password that a user entered.
    - `loginButtonHandler()`
      - Request login to backend, get user hash key
      - If a user succeed to login, this page will be redirected to recent schedule page.
      - If a user fail to login, the reason of login failure will be spanned below the password input tag. 
2. Sign Up
    - `username`
      - User id that a user entered, this value always be checked to be  email format.
    - `password`
      - User password that a user entered.
    - `password_confirm`
      - Password confirm that a user entered. This value is expected to be same with `password`.
    - `nickname`
      - User nickname that a user entered.
    - `is_confirm_failure`
      - Boolean value
      - If the password and password confirm value are not same, this value will be true o.w. false.
    - `checkUsername()`
      - The username that user entered must be  identical under the database.
      - When a user click `check` button next to the username input tag, this handler will request `checkUsername`.
      - If the claimed username is already in the database, the value of the username input tag would be `null` and alert.
      -  If the claimed username is not in the database, the `check` button is `disabled` until the user change the username value.
    - `signUpButtonHandler()`
      - Request new user information  to backend, get user hash key
      - Redirect to login page when signUp is succeeded.

3. My Schedule Profile
4. User Schedule Profile
5. Create Schedule
6. Edit Schedule
7. Travel Schedule Detail
8. Schedule Setting
9. Header
10. Search Tab
11. Recent Schedule
12. Search Schedule
13. User Profile
14. 400, 404, 500 Error

### Components
1. Calender
2. ScheduleHeader
2. ScheduleList
3. TravelHeaderBlockView, TravelHeaderBlockEdit
4. TravelDayBlockView, TravelDayBlockEdit
5. TravelUnitBlockView, TravelUnitBlockEdit
6. TravelOverviewBlock
7. UserProfile

### Reducers(with actions)
1. User
2. Schedule
3. Place
4. Comment
5. TravelBlock