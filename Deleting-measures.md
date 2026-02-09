Sometimes we'll need to remove a measure from the website.

This can be done from the Django shell on largeweb2:

```
inglesp@largeweb2:~$ sudo su - hello
hello@largeweb2:~$ openp
((.venv31211) ) hello@largeweb2:/webapps/openprescribing/openprescribing$ ./manage.py shell
Python 3.12.11 (main, Aug 12 2025, 11:13:23) [GCC 14.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from frontend.models import Measure
>>> m = Measure.objects.get(pk="lpdoxazosin")
>>> m
<Measure: Items which should not routinely be prescribed in primary care - doxazosin modified release>
>>> m.delete()
(598350, {'frontend.MeasureValue': 598288, 'frontend.MeasureGlobal': 61, 'frontend.Measure': 1})
>>> 
```