Welcome to the **ncbi-vdb** wiki!

This repository contains sources for the tools previously contained in sratoolkit. The latter is deprecated and will be removed on March 1st, 2015.

Release 2.4.4 contains several improvements, the most important of which is in the area of networking. A bug in our networking code was introduced recently that allowed HTTP server connection resets to go undetected, which manifested itself as a "corrupt blob" error. What was happening was that the download-on-demand code was properly detecting a dropped connection, but failing to report it to consuming code. The latter in turn saw blobs of invalid data, and correctly reported that they were corrupt.

The most common manifestation of this problem was with fastq-dump (see sra-tools), which seemed to encounter a corrupt blob error after dumping some number of reads. The reported problem was correct. However, the source of the error was not a corrupt download, but instead was the result of dropped connections with the HTTP server.

This release corrects the problem with unreported cases of dropped connections, and so restores the expected behavior.

ncbi-vdb depends upon includes from its sister repository **ngs**. The latter contains a new API that we will be using as the basis for tools introduced in the future.