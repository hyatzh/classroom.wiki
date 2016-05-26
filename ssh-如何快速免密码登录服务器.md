# 说明
* 不要在跳板机做下面的操作!
* windows不使用（包括cygwin）
* 本质上把本地伪装成跳板机

# 第一步，拷贝密钥
    $ mkdir -p ~/.ssh/persist
    # scp 用户名@跳板机:~/.ssh/id_rsa ~/.ssh/id_rsa.cn6  #拷贝跳板机的密钥到本地，不同的跳板机可以起不同的名字，比如id_rsa.cn8
    $ scp 跳板机:~/.ssh/id_rsa ~/.ssh/id_rsa.cn6
    $ cd .ssh
    $ ssh-keygen -p
    Enter file in which the key is : id_rsa.cn6 # 输入刚才的拷贝的密钥文件名
    Enter old passphrase: # 输入passphrase
    Key has comment 'id_rsa.cn6'
    Enter new passphrase (empty for no passphrase): # 直接回车
    Enter same passphrase again: # 直接回车
    Your identification has been saved with the new passphrase.

# 第二步，修改 ~/.ssh/config 文件
    # gateway servers
    Host cn6
        Hostname 跳板机地址
    
    # server
    Host *.cn6
        ProxyCommand ssh cn6 exec nc %h %p 2>/dev/null
        IdentityFile ~/.ssh/id_rsa.cn6
    
    Host *
         User 登录用户名 # 如果本机的用户名和服务器上的不一致，需要配置这个，一致可以不用配置
         ServerAliveInterval 30
         ControlMaster auto
         ControlPath ~/.ssh/persist/master-%r@%h:%p
         ControlPersist yes

    # 如果有其他跳板机需要同上继续添加
    # gateway servers
    Host cn8
        Hostname 其他跳板机地址
    
    # server
    Host *.cn8
        ProxyCommand ssh cn8 exec nc %h %p 2>/dev/null
        IdentityFile ~/.ssh/id_rsa.cn8
    
    Host *
         User 登录用户名
         ServerAliveInterval 30
         ControlMaster auto
         ControlPath ~/.ssh/persist/master-%r@%h:%p
         ControlPersist yes

# 第三步，OK!