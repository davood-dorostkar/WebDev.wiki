## Remove URL from google index
remove from Search console:

select `Removals`:

![](https://github.com/davood-dorostkar/WebDevel/blob/main/images/gsc-removals-menu.jpg)

select one choice:

![](https://github.com/davood-dorostkar/WebDevel/blob/main/images/google-temporary-remove-url.jpg)

remove from site backend with 410(Gone) error in Django:

in `urls.py`:
```
from django.urls import path, re_path
re_path(r"^gone-address/", views.gonePage)
```
in `views.py`:
```
@csrf_exempt
def gonePage(request):
    return HttpResponse(status=410)
```
or more custom:
```
     return render(
         request,
         "CUSTOME_PAGE.html",
         status=410,
     )
```