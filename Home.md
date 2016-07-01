# Lineminer

A tool for "distant reading" via word searches in temporalized text files, for example CSVs where every line is a textual unit with timestamp (tweet, comment, etc.). Currently supports files exported from Netvizz, YouTube Data Tools, and DMI-TCAT.

# Requirements

Lineminer uses basic PHP for server-side processing and JavaScript for interface and visualization. An SSD is recommended when working with larger files.

# Installation

Git or download files into a directory on your server/machine. Make sure that the script can read from /data and /stopwords, and write to /output.