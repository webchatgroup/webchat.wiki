# This system is used for internal group

The system includes 3 applications as shown below
* Wechat client
* Backend Application
* Web Application


## Wechat client

### Role: 
wechat user

### Use case:
subscribe<br> 
unsbuscribe<br>
send suggestions<br>
receiving feedback(weekly report)<br>

## Backend Application
### Role:
NA
### Use case:
process suggestions<br>
process user event (message, subscribe/unsubscribe, active)<br>
generate weekly report<br>

## Web Application
### Role:
Manager<br>
Administrator<br>
Regular User?<br>

### Use case:
login(All roles)<br>
logoff(All roles)<br>
show suggestion list(Manager)<br>
approve suggestion(Manager)<br>
reply suggestion(Manager)<br>
statics - subscriber, suggestion number, daily activities(Administrator)<br>


# Data definition

## Suggestion
create timestamp
message
status (new/approved/denied/replied)
reply message
reply timestamp

## Web User
user id
user name
passcode
last logon time
role

## Statistics
day
new suggestion count
activity count


