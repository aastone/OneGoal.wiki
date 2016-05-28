Welcome to the OneGoal wiki!
# Notifications  
##(本地通知的信息，由系统管理)  

唯一标识符：goal_create_date   : kOGGoalNotificationInfo  
其他标识符：goal_alert_weekday : kOGGoalNotificationDetailInfo

***
# Goal  
##（创建的每一个 Goal 中所包含的信息）  
name - 标题 - String  
createTime  
startTime  
status - 目前的状态：正在进行、暂停、已完成、未完成（已结束） - Int - TODO  
plan - 当前Goal的计划，或描述  
dailyMark - 每日的总结（之后做） - 里面存字典格式，用日期当key - TODO  
reserve   
assumeEndTime  
actualEndTime  
others: todayCompleteFlag \ todayCompleteStatus \ todayCompleteTimes \ completeStatus  

***
# Schedules

START -> 1.create a new goal -> 2.add optional info (e.g. alert \ plan \ set a deadline) -> 3.change optional info -> 4.record daily complete status (todo, present something) -> 5.alert you -> 6.get things done -> OVER  
  
1. Create a new goal  
  Just type a goal name then save into CoreData, based on createDate  
2. Add optional info  
   Optional info: alert time \ plan \ deadline   
3. Change optional info  
  User can change optional info anytime he want?  
4. Record daily complete status  
   This needs real work, and you should plan it well before you start to write things about it.  
5. Alert user  
   Just alert user, and when user clicks into the app, should present the goal user clicked?  
6. Get things done  
   Finished, Unfinished but over, Unfinished but it's deadline, Unfinished but paused, Delete, Ongoing  
  
  
Other issues:  
* Add a widget in Notification Center (like daily record or other things)
* Personal alert sound  
* Share \ iCloud 


  
Is this the whole timeline with this App?  



