# 🧪 Plugin test cases
Here you will find documented test cases that are about front end layer of the plugin. Things like adding, removing, tagging, etc.

### 📝 Test Case ID: `PLUGIN-001`

**Title**: Rem selection & adding powerup to single rem

**Test Steps**:
1. add powerup to single rem with slash command `/remind me` 

**Expected Result**:  
- Should add powerup to single rem
- Should add default date as today
- should add default time as now + 15 minutes

***

### 📝 Test Case ID: `PLUGIN-002`

**Title**: Rem selection & adding powerup to multiple rems

**Test Steps**:
1. Select multiple rems wit mouse or keyboard
2. add powerup via slash command `/remind me`

**Expected Result**:
Each of rem should have:
- powerup added
- default date as today
- default time as now + 15 minutes

***

### 📝 Test Case ID: `PLUGIN-003`

**Title**: Removing single rem should remove the powerup

**Test Steps**:
1. remove single rem tagged with the powerup by backspace

**Expected Result**:
- Rem should disappear and slots / properties of reminder should disappear as same as the powerup

***

### 📝 Test Case ID: `PLUGIN-004`

**Title**: Removing single powerup with `x` button on the powerup should remove its properties / slots

**Test Steps**:
1. remove powerup by clicking on its `x` button

**Expected Result**:
- Rem should remain the same but its slots / properties should disappear 
- Rem powerup should disappear

***

### 📝 Test Case ID: `PLUGIN-005`

**Title**: User should be able to edit date & time

**Test Steps**:
1. Edit date for the reminder
2. Edit time for the reminder

**Expected Result**:
- Date should be able to change via calendar picker
- Time has no validation and it is simple text field

***

### 📝 Test Case ID: `PLUGIN-006`

**Title**: Edition should trigger API call (debounced)

**Test Steps**:
1. Change tagged rem text
2. Change reminder time
3. Change reminder date
4. Remove reminder powerup by `x` button
5. remove rem itself

**Expected Result**:
- Each of the actions above should call API call once. Action should be debounced so only one API call if actions were made within 2 seconds

***

### 📝 Test Case ID: `PLUGIN-007`

**Title**: Api call should be triggered on Remnote load

**Test Steps**:
1. Reload remnote (you can reopen app or use `cmd + r` shortcut)

**Expected Result**:
- At plugin load there should be an API call with all of the reminders

*** 

### 📝 Test Case ID: `PLUGIN-008`

**Title**: When no chat id passed in settings - command cannot be called

**Test Steps**:
1. Remove `chatId` form plugin settings (in app)
2. Try to add powerup to some rem via `/remind me`

**Expected Result**:
- Remind command should have additional text like `<-- you could not use it without chatId` or something like this
- Calling that command should also show remnote informational toast 