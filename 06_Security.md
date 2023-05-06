![recaptcha](https://github.com/davood-dorostkar/WebDev/blob/main/images/recaptch_architecture.jpg)
## reCaptcha
1. Make an account in [recaptcha](https://www.google.com/recaptcha/admin/create) website
2. Add your keys to django `settings`:
```py
GOOGLE_RECAPTCHA_SITE_KEY = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
GOOGLE_RECAPTCHA_SECRET_KEY = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
```
3. Add this script to HTML:

>the `ajaxHandler()` does your website communications in frontend
```html
<script src="https://www.google.com/recaptcha/api.js?render={{recaptcha_site_key}}"></script>
<script defer>
  function checkCaptcha() {
    grecaptcha.ready(function () {
      grecaptcha.execute("{{recaptcha_site_key}}", { action: "submit" }).then(function (token) {
        ajaxHandler(page, token);
      });
    });
  }
</script>
```
4. Link the function to a button:
```html
<form method="post" id="order-form" class="orderPopup">
  <div class="submit" id="submit" onclick="checkCaptcha()">OK</div>
</form>
```
5. Change your `views`:

>For `Get` method, the backend gives `site key` to the frontend. for `Post` method, the frontend gives `token` to the backend.
```py
@csrf_exempt
def main_page(request):
    if request.method == "GET":
        return render(
            request,
            "dir-to-page.html",
            {
                "recaptcha_site_key": settings.GOOGLE_RECAPTCHA_SITE_KEY,
            },
        )

    else:
        ManageForm(request)
```
6. Define `ManageForm` for the `post` method:
```py
def ManageOrder(request):
    recaptcha_response = request.POST.get("g-recaptcha-response", "noCaptcha")
    data = {
        "secret": settings.GOOGLE_RECAPTCHA_SECRET_KEY,
        "response": recaptcha_response,
    }
    r = requests.post("https://www.google.com/recaptcha/api/siteverify", data=data)
    result = r.json()
    if result["success"] == True:
        ### INTERNAL SITE AJAX JOBS ###
    else:
        return HttpResponse("Error in captcha code")
```
7. Install and import `requests`:
```bash
pip install requests
```
```py
import requests
```