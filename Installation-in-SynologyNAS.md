In order to start this version of Sick-Beard in a Synology NAS run theses steps:

In Custom Sick-Beard, add 
ForkURL: https://github.com/junalmeida/Sick-Beard.git
Branch: torrent_1080_subtitles

Access your NAS via ssh and:

1. - Download https://raw.github.com/pypa/pip/master/contrib/get-pip.py using wget to a location (/volume1/public/pythonPip)

2. - Run from /usr/local/python/bin/
        ds>./python /volume1/public/pythonPip/get-pip.py

3. - Add these modules:
* ./python pip install six
* ./python pip install babelfish
* ./python pip install requests
* ./python pip install enzyme
* ./python pip install chardet

Or just add:
* ./python pip install subliminal
