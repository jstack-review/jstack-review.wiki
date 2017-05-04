Besides pasting a thread dump in the form or selecting a file you can also import a thread dump from certain websites.

The functionality is limited to websites which have the proper _CORS_ security settings to allow the browser to retrieve the data from these pages.

The following sites are known to work:
* Gist†
* GitHub†; any file in the repository

The passed URL needs to refer to the raw data, so without any HTML lay-outing. The the sites mentioned above with a † the URL to the raw content will automatically be corrected for your convenience.

Importing a thread dumb can be done by simply pasting the URL to the dumb in the text area and press analyze. 

Alternatively you can place the URL as query parameter in the browser's location. This even allows you pass links to specific parts of the analysis to others. For example:
* https://jstack.review/?https://gist.github.com/elmuerte/c72560a6396b9e25d709d9d33c672c99#tda_1_thread_0x000000003043c000
* https://jstack.review/?https://github.com/irockel/tda/blob/master/tda/test/none/java8dump.log
