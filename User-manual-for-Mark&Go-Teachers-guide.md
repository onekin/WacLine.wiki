This new version of Mark&Go supports rubric creation over moodle. While we are preparing a good documentation for Mark&Go, please check a [small video](https://www.youtube.com/watch?v=4ZPBlIibqzw&feature=youtu.be) to learn how to use Mark&Go to assess students' assignments.

# Automatic annotated file submission to moodle feedback
Now it is possible to enable the option to let Mark&Go create and submit an annotated version of the file you are marking (an HTML file including student assignment text and annotations and comments you made).

You must have Feedback files option activated in your assignment configuration in Moodle.
[[images/FeedbackFilesOption.png]]

Download (right click -> save link as) [this file](https://github.com/onekin/WacLine/wiki/resources/MarkLetExampleFile.html) and open in your browser as an example of what your students will receive.

It will be uploaded in Moodle everytime you make a comment or mark student's assignment using the rubric-based sidebar. This option is available for students assignments if they are plain-text-like files (.java, .txt, .xml, etc.). It won't work for PDF documents due to the following issue https://github.com/onekin/WacLine/issues/63 that makes PDF file generation for too long and technically will overload Moodle with highly-frequent file submissions.

To enable this option move to Mark&Go's options right-clicking on the Mark&Go icon on top right corner.
![](https://user-images.githubusercontent.com/6429012/101635877-d6b29f80-3a2a-11eb-92e5-d0abb36b3b9f.png)