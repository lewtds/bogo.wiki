Test phrase (try to type it in as fast as possible): _Không có loài vật nào thường được công chúng biết đến nhiều như con mèo_ (Khoong cos loaif vaatj naof thuowngf duowcj coong chungs bieets ddeens nhieeuf nhuw con meof).

Commit: https://github.com/lewtds/bogo/commit/7cb2d33039f757ec3030055824f2069112486617

### Gtk+ 2

Test case  | App Version | Result | Explanation
------------- | ------------- |----- | ----
Firefox @ Search box | 36.0.4 | :heavy_check_mark:
Firefox @ Facebook comment box  |  | :question: | sometimes the backspaces will not be processed: 'khongông'
Firefox @ Google Docs  |  |  :heavy_check_mark: 
Firefox @ https://gist.github.com | | :heavy_check_mark:
Firefox @ https://gist.github.com with ACE Editor enabled || :heavy_check_mark:
Chromium @ Search box |  41.0.2272.101 | :heavy_check_mark:
Chromium @ Facebook comment box  | | :heavy_check_mark: 
Chromium @ Google Docs  | | :question: | Sometimes, one more unanticipated backspace will be processed: 'kông' instead of 'không'
Chromium @ https://gist.github.com || :heavy_check_mark:  | 
Chromium @ https://gist.github.com with ACE Editor enabled | | :heavy_check_mark: | -
Terminator | 0.97 | :heavy_check_mark:
Pluma | 1.8.1 | :heavy_check_mark:
Geany | 1.24.1 | :heavy_check_mark:
Inkscape's text tool (F8) | 0.91 | :heavy_check_mark:
Gimp's text tool | 2.8.14 | :heavy_check_mark:
LibreOffice Writer with GNOME extension | 4.3.6.2 | :heavy_check_mark:
Sublime Text 3 | Build 3059 | :x: | Cannot commit text
GVim | 7.4.663 | :heavy_check_mark: 

### Gtk+ 3

Test case  | App Version | Result | Explanation
------------- | ------------- |----- | ----
Gedit | 3.14.3 | :heavy_check_mark:
GNOME Shell @ Search box  | 3.14.3  | :heavy_check_mark: 
GNOME Terminal  | 3.14.2 | :x: | Doesn't seem to load the plugin, raw key press echoed.
GNOME Web (epiphany) | 3.14.2 | :x: | meof -> meè (every time)