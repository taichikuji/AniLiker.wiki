Hello! This is a guide on how to get **AniLiker** working. If anything changes, I will try to make sure everything stays updated!

So, first of all, we have two options to get AniLiker working. The first one is through the GH project, which means:

1. Download the project as a ZIP, or git clone it.
2. Once you have the project on your computer, start by checking the .env.example .<br/>
Before anything, copy, or rename the file to .env .<br/>
You definitely want to change those empty values with the ones you created, You can see how to do it with my other guide: [Create API client](Create-AL-API-Client) . <br/>
Once you have this, you can start:
3. Run `main.py`, this should happen:
```bash
(.venv) @taichikuji ➜ /workspaces/AniLiker (master) $ /workspaces/AniLiker/.venv/bin/python /workspaces/AniLiker/main.py
Your Oauth2 url is ('https://anilist.co/api/v2/oauth/authorize?response_type=code&client_id=XXXX&redirect_uri=XXXX&state=XXXX', 'XXXX') .
 Visit the url and login, then paste the full redirect URL here
==============
IF YOU GET A INSECURE HTTP ERROR, REPLACE HTTP WITH HTTPS
==============
>
```
4. You should be able to copy and paste your Oauth2 url onto the browser. You can also click on the link and it should send you to your preferred browser.
5. Once this happens, input your AniList credentials, or, if you’re already logged in, it should give you the url. This can be a bit confusing to some, so I will explain what happens.<br/>
**Essentially, it will give you a url with a code that leads to the domain you input on your AniList redirect URI. This means, in my case, it will create a https://localhost response url. For you, it might be different. I suggest using https://localhost as a redirect URI to evade issues.**
6. The response URL should be like this: ``https://localhost/?code=XXXX`` <br/>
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
7. If you get to this point, everything is working as intended! Congratulations!
Now the only thing you need to know is to maybe check this guide to know how to modify what kind of posts you want to like or not: [How to use the Query options](How-to-use-the-QUERY_OPTIONS-in-AniLiker) . <br/>
By default it uses all options, you might want to change that if you’re not that kind of person.