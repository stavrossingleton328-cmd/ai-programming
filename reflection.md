* What was the most challenging part of connecting Streamlit to ADK?
* How does session state change the user experience compared to a stateless interface?
* If you were to add one feature to make this feel like a "real" product, what would it be and why?

I am really struggling with getting this to work. First it's "Replace the contents of the default app.py file with the contents of minimalapp.py provided with this lab." 
and then "Now open both minimalapp.py and app.py in VS Code. We'll use the Compare feature to understand what changes between versions."
So I copy and pasted minimalapp.py into app.py.
How am I supposed to compare differences with two files that are the same thing?
What I ended up doing was reverting app.py to how I had it, and then selected them for comparison. 

I was also getting issues with line 16 in the app.py, which I changed to be "from google.adk.runner import Runner" as per google search results. 
Looking through the minimalapp.py file uploaded in Brightspace, it's the same as the code snippits in the Part 3 lab doc. 

I was also having issues with the initial streamlit run app.py 
I was getting an error that the file was not found, so I phoned my friend and he suggested running strealmit run campus_agent/app.py and that launched the web interface.

My thoughts are disorganized, I don't yet know why it's not working. I will try again tomorrow. 