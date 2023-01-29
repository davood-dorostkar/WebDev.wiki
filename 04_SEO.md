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
## Add site to G Analytics
[Best explanation](https://www.youtube.com/watch?v=6upqv3kaIIk)
### with Google tag manager:
add this to page head:
```
<!-- Google Tag Manager -->
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-552BFWP');</script>
<!-- End Google Tag Manager -->
```
add this to page body (optional):
```
<!-- Google Tag Manager (noscript) -->
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-552BFWP"
height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
<!-- End Google Tag Manager (noscript) -->
```
then configure it in the GTM dashboard.

### with Google tag (if you do not want to use GTM):

[Link](https://developers.google.com/analytics/devguides/collection/gtagjs)
```
<!-- Global site tag (gtag.js) - Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){window.dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### with analytics.js (Legacy):

[Link](https://developers.google.com/analytics/devguides/collection/analyticsjs/)
```
<!-- Google Analytics -->
<script>
(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
})(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

ga('create', 'UA-XXXXX-Y', 'auto');
ga('send', 'pageview');
</script>
<!-- End Google Analytics -->
```

## Add site to GSC
### 1. verify with GA

### 2. verify with adding this meta tag to main page's `head`: (copy from GSC)
```
<meta name="google-site-verification" content="***************" />
```
### 3. **BEST PRACTICE** (adding whole domain via server settings)

![](https://github.com/davood-dorostkar/WebDev/blob/main/images/gsc-dns1.webp)
![](https://github.com/davood-dorostkar/WebDev/blob/main/images/gsc-dns2.webp)
![](https://github.com/davood-dorostkar/WebDev/blob/main/images/gsc-dns3.webp)
![](https://github.com/davood-dorostkar/WebDev/blob/main/images/gsc-dns4.webp)
![](https://github.com/davood-dorostkar/WebDev/blob/main/images/gsc-dns5.webp)