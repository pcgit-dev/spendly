Add two links to footer in @templates/base.html  
1.Term and Condition
2.Privacy Policy
Both should be plain text links,no special styling needed for now.
Do not modify anything on page.

Create a new "Terms and Condition" page for spendly 
1. Add new route in [@app.py] (http://app.py): 
Get /terms renders @templates/terms.html

2. Create @templates/terms.html with generic terms and conditions content
appropriate for an personell expense trackign app.
Include sections like Acceptence of terms ,Use of service,User data,Limitations of liablity,changes to terms .Extend base.html if exsist else march style with landing.html

3.Update Terms and Condition footer link href from "#" to "/terms" in @base.html

Create a new "Privacy Page" page for spendly 
1. Add new route in [@app.py] (http://app.py): 
Get /privacy renders @templates/privacy.html
2. Do the same as what you did for  terms and condition.
3. Create @templates/privacy.html with generic privacy policy with the content appropriate for an personell expense tracking app. Include sections like : Data we collect,How we use your data ,Data Storage,Third party services and contact us .
4. Update 
Privacy Policcy footer link href from "#" to "/privacy" in @base.html
5. Make sure the apperance looks like website theme

I have attached screnshot for updated spendly hero section design shared by design team .

Modify only hero section  in @templates/landing.html and @static/css/style.css


Add Modal to @templates/landing.html


