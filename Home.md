Welcome to the PythonCode wiki!

Github for win7(2014)
[Github for win7(2014)](http://www.slideshare.net/rippleblue2002/github-for-win7)

##問題1：
第三章作業要把代表人名改成第一個字大寫things=["mozzarella","cinderella","salmonella"]，things.capitalize()為什麼錯誤呢
有沒有指令可以同時把M,C,S都改成大寫?

########回答
things=["mozzarella","cinderella","salmonella"]
things_new = ",".join(things)
things_new = things_new.title()
things_new.split(",")
things_new

