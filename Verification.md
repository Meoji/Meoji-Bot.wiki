# **Verification - Human Verification.**

<a href="#Meoji Is Cool"><img src="https://avatars1.githubusercontent.com/u/4284691?v=3&s=200" title="Meoji is good, so why aren't you using it?" alt="Meoji is good, so why aren't you using it?"></a>

*Our anti-bot verification system ensures that every user who joins the server is who they say they are.*

*It also prevents alternative accounts from joining, and dissallows the use of proxies, or virtual private networks.*

# Usage

**`!ModuleName Option`**

---

# Modules

**`MaxJoinsPerMinute`**

*A parameter to restrict the total number of users allowed to join the server on a per minute basis.*

---

**`MaxJoinsIdenticalNames`**

*A parameter to restrict the total number of users allowed to join the server with matching names on a per minute basis.*

---

**`MaxJoinsForbiddenNames`**

*A parameter to restrict users from joining the server if their username contains phrases such as zalgo, abusive or otherwise unwanted names, which can be found in the configurable blacklisting document.*

---

**`MaxModerativeBansGlobal`**

*A parameter to restrict staff from mass creating and deleting roles, channels, and categories, muting, kicking, and banning, and deafening users on a per minute and hour basis.*

---

**`MaxModerativeBans`**

*A parameter to restrict a specific member from mass creating and deleting roles, channels, and categories, muting, kicking, and banning, and deafening users on a per minute and hour basis.*

---

**`AutoDeleteOffendingMessage`**

*A parameter to remove the message and contents of an offending user.*

---

# **Options**

Enabling a module:
**`!ModuleName`**

---

Disabling a module:
**`!ModuleName`**

---

Setting a module to true:
**`!ModuleName TRUE`**

---

Setting a module to false:
**`!ModuleName FALSE`**

---

# Default Triggers

**`MaxJoinsPerMinute = 3`**

**`MaxJoinsIdenticalNames = 1`**

**`MaxJoinsForbiddenNames = 0`**

**`MaxModerativeBansGlobalPerMinute = 3`**

**`MaxModerativeBansGlobalPerHour = 7`**

**`MaxModerativeBansPerMinute = 7`**

**`MaxModerativeBansPerHour = 7`**

**`AutoDeleteOffendingMessage = TRUE`**

---

# Examples

**`!configure MaxJoinsPerMinute 5`**

**`!configure AutoDeleteOffendingMessage FALSE`**

**`!configure MaxModerativeBansPerHour FALSE`**