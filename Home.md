# This system is used for internal group

The system includes 3 applications as shown below
* Wechat client 
* Backend Application (Java, Spring, Mysql, Tomcat, Spring MVC)<br>Jack, Phoenix, David, Paul
* Frontend Application (bootstrap, AngularJS2.x, Typescripts, Webpack, Yarn)<br>Cael, Ian, David, Phoenix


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
create timestamp<br>
message<br>
status (new/approved/denied/replied)<br>
reply message<br>
reply timestamp<br>

## WebUser
user id<br>
user name<br>
passcode<br>
last logon time<br>
role<br>

## Statistics
day<br>
new suggestion count<br>
activity count<br>


