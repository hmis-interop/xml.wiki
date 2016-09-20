To validate XML docs against a schema, you don't have to write a validator; they are already written for the programming language you are using.  I use Java, and Java has two main XML Schema 1.1 validation libraries you can use: Xerces and Saxon.

For my specific methodology, this is how I validate XML Schema 1.1 (make sure you use a 1.1 validator, specified with the "-xsd11" switch): 

cd ~/validate11
java -cp xercesSamples.jar:xml-apis.jar:xercesImpl.jar:org.eclipse.wst.xml.xpath2.processor_1.1.0.jar:cupv10k-runtime.jar jaxp.SourceValidator -f -xsd11 -i /home/eric/HUD_4_0_4101_20.xml

And I run this from a directory that has the schema I want to validate with (HMIS XML 4.0.1).  And the contents of the validate11 folder are: 

eric@eric-X1:~/validate11$ ls -al
total 2672
drwxrwxr-x  5 eric eric    4096 Mar 23 19:28 .
drwxr-xr-x 42 eric eric    4096 Mar 23 19:30 ..
drwxrwxr-x  3 eric eric    4096 Feb 24 17:31 bin
-rw-rw-r--  1 eric eric     593 Nov  5 23:04 .classpath
-rw-r--r--  1 eric eric    8980 Nov 26  2010 cupv10k-runtime.jar
-rw-rw-r--  1 eric eric  266879 Mar 23 19:28 HUD_HMIS.xsd
-rw-r--r--  1 eric eric  548227 Nov 26  2010 org.eclipse.wst.xml.xpath2.processor_1.1.0.jar
-rw-rw-r--  1 eric eric     369 Nov  5 22:25 .project
drwxrwxr-x  2 eric eric    4096 Feb 24 17:31 .settings
drwxrwxr-x  3 eric eric    4096 Feb 24 17:31 src
-rw-rw-r--  1 eric eric       0 Feb 24 18:00 validation_output.txt
-rw-r--r--  1 eric eric 1474793 Nov 26  2010 xercesImpl.jar
-rw-r--r--  1 eric eric  175697 Nov 26  2010 xercesSamples.jar
-rw-r--r--  1 eric eric  220536 Nov 26  2010 xml-apis.jar


Further reading on Xerces: https://xerces.apache.org/xerces2-j/faq-xs.html#faq-1
Here's a link to where you can get the Xerces standalone validator (get the Xerces2 Java Binary zip or tar.gz): http://xerces.apache.org/mirrors.cgi