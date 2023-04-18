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

TBD



