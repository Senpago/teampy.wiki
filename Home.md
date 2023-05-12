# Setup  
  Requirements:
   * Python 3.5 =<
   * Python module `requests` <br>
     ```sh
     pip install requests 
      ```
***
Setup:

  1. Download latest release [here (direct download)](https://github.com/Wargamer-Senpai/teampy/releases/latest/download/teampy.zip)  
  2. unzip folder in your desired destination  
  3. edit `config.py`    
      * configure `matrix_username` and `matrix_password`, these can be retrieved with the [TS5 Extractor](https://github.com/Gamer08YT/TS5Extractor)<br>  
  4. open console (cmd or bash) and run      
     ```sh
     python main.py
      ```
      
***
All config paramters explained:  
|Paramter|Meaning|Examples|
|---|---|---|
|matrix_base_url|set to which homebase the bot should connect|https://chat.teamspeak.com|
|matrix_username|set the username of the account you want to use|aefaefaefaefaefa354354354354===|
|matrix_password|set the password of the account you want to use|JkFpIopKKKtdf55uimne69|
|bot_admin|set yourself as admin. To get your identifier,<br> just run the bot and execute `!whoami`, then it will be printed|@rf5vjqmalallfdf48vg32420rrxlsibkrackg4j5pfquk3bt69zii===:chat.teamspeak.com|
|matrix_join_rooms|sets if the bot should join other rooms he gets invited to or<br> accept friend requests|True|
|giphy_api_key|used to get gihpy gifs, default api key is rate limited.<br> you can request you own if wanted|JukUjkllöpop69I134Verr694523Rinn|
|status_text|set a desired status message|✨ vibing ヾ(•ω•`)o ✨|
|presence_state|currently broken, looks like the homebase ignores this paramter|Online|
|stats_visible|set if normal users or only admins can see the stats of the bot. (Nothing sensitive will be printed, just funny numbers)|public|
|bad_word_checks|if some person sends a bad word (see modules/bad_words.py) the bot would respone with a gif|False|
|command_prefix|set how the commands should start <br>(every command name can be adjusted, if desired)|!|



# Commands Overview and Examples
you can test the bot yourself, just add `teampy@myteamspeak.com` to your contacts  
<br>
## General
### !gif:   
![image](https://user-images.githubusercontent.com/77844672/233781468-ad3a85d0-34e7-4774-ac6c-17dc28d15ab1.png)

### !gif \<string\>
![image](https://user-images.githubusercontent.com/77844672/233781509-15c72e8d-e578-4ef9-9555-804cd2c23921.png)

### !eth  
![image](https://user-images.githubusercontent.com/77844672/233781522-1171fef9-1938-4a90-bee8-e48b2552b2bc.png)

### !btc  
![image](https://user-images.githubusercontent.com/77844672/233781570-6669a30c-914e-41b1-9bbb-67499f77ac9d.png)

### !whoami
![image](https://user-images.githubusercontent.com/77844672/233781997-240de786-3e98-45dc-908c-2e8c7d1f78e3.png)

### !whois \<identifier\>
![image](https://user-images.githubusercontent.com/77844672/233782002-7bf8457e-25ef-4c5b-83dd-b757e8eda007.png)

### !roll  
![image](https://user-images.githubusercontent.com/77844672/233788081-111ac89a-89f1-46a0-99b4-ae0a8eeef955.png)


### !poll \<string\>
Example 1, without custom emojis:  
![image](https://user-images.githubusercontent.com/77844672/233787920-f6dcb2c8-241c-467c-b784-050544d1a07a.png)  
Example 2, with custom emojis:  
![image](https://user-images.githubusercontent.com/77844672/233788022-f4c352ce-6321-4aaa-b651-b4311d08be97.png)

## Admin 
### !admin version
![image](https://user-images.githubusercontent.com/77844672/233782231-6387a283-21a0-4af9-a2aa-16f28534b9fb.png)

### admin health
![image](https://user-images.githubusercontent.com/77844672/233782333-d0afc7f9-8412-4545-81ef-55fd9bbd05b7.png)

### !admin stop
![image](https://user-images.githubusercontent.com/77844672/233782343-25a8545c-1c5a-4e5a-9406-8161ec1de2a8.png)  
(process exited on server)

### !admin restart
![image](https://user-images.githubusercontent.com/77844672/233782474-a6db2d7a-9eba-40b0-9792-913e0cd60c55.png)  
(process restarted on server, should react after some seconds again)

### !admin leave-room
![image](https://user-images.githubusercontent.com/77844672/233782545-3d1463a7-24d0-40af-8ea4-23b455e912ad.png)

### !admin stats
![image](https://user-images.githubusercontent.com/77844672/233782630-24f317a2-8840-4f67-932f-d228a8c7b6ef.png) 

### !admin reload
![image](https://user-images.githubusercontent.com/77844672/233782716-67d105df-27a8-4bc2-b0cc-9f657b4cddf4.png)

### !admin autojoin
![image](https://user-images.githubusercontent.com/77844672/233782767-bdce1854-a825-455a-96b3-26bc4062c27f.png)

