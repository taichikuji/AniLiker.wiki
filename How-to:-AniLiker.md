Hello! This is a guide on how to get **AniLiker** working. If anything changes, I will try to make sure everything stays updated!

So, first of all, we have two options to get AniLiker working. The first one is through the GH project, the other one is through Repl.
## Local Method

1. Download the project as a ZIP, or git clone it.
2. Once you have the project on your computer, start by checking the .env.example .<br/>
Before anything, copy, or rename the file to .env .<br/>
You definitely want to change those empty values with the ones you created, You can see how to do it with my other guide: [Create API client](Create-AL-API-Client) . <br/>

## Repl Method
This method involves using the @OkWeeb Repl.it service: <a href="https://replit.com/@OkWeeb/AniLiker"><img src="https://repl.it/badge/github/taichikuji/aniliker" /></a><br/> This is a specific version of AniLiker where dotenv is not used. If you're concerned about privacy regarding Repl.it, stick to the [Local Method](How-to:-AniLiker#Local-Method). No information is going anywhere and this version is also open source. I just modified it to make it easier for anyone to use through Repl.
1. To run it, just press on the green "run" button. Wait for a few seconds to start.
2. Once it starts, paste the information it asks you, it should ask you first the ID, the secret and redirect URI. In that order. <br/>

## Running AniLiker
Once you have this, you can start:
1. Run `main.py`. This should happen:
```bash
(.venv) @taichikuji ➜ /workspaces/AniLiker (master) $ /workspaces/AniLiker/.venv/bin/python /workspaces/AniLiker/main.py
Your Oauth2 url is ('https://anilist.co/api/v2/oauth/authorize?response_type=code&client_id=XXXX&redirect_uri=XXXX&state=XXXX', 'XXXX') .
 Visit the url and login, then paste the full redirect URL here
==============
IF YOU GET A INSECURE HTTP ERROR, REPLACE HTTP WITH HTTPS
==============
>
```
2. You should be able to copy-paste your Oauth2 url into the browser. You can also click on the link and it should send you to your preferred browser.
3. Once this happens, input your AniList credentials, or, if you’re already logged in, it should give you the url. This can be a bit confusing to some, so I will explain what happens.<br/>
**Essentially, it will give you a url with a code that leads to the domain you input on your AniList redirect URI. This means, in my case, it will create a https://localhost response url. For you, it might be different. I suggest using https://localhost as a redirect URI to evade issues.**
4. The response URL should be like this: ``https://localhost/?code=XXXX`` <br/>
We copy-paste the response URL. Should give you this response if everything worked correctly:
```bash
==============
IF YOU GET A INSECURE HTTP ERROR, REPLACE HTTP WITH HTTPS
==============
> https://localhost/?code=XXXX
AL Token has been saved on dotenv file
Input a username!
>
```
5. If you get to this point, everything is working as intended! Congratulations!
Now the only thing you want to know is to maybe check this guide to modify what kind of posts you want to like or not: [How to use the Query options](How-to-use-the-QUERY_OPTIONS-in-AniLiker) . <br/>
By default it uses all options, you might want to change that if you’re not _that kind_ of person.