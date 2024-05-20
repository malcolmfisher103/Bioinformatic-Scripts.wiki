Welcome to the Bioinformatic-Scripts wiki!

This page is for documentation on the various scripts and notebooks in this repositroy and also some general coding information.

Yes, you can convert Windows line endings (CRLF) to Unix line endings (LF) directly from the Linux command line using tools like dos2unix, sed, awk, or tr. Here are a few methods:

Using dos2unix: If it’s not already installed, you can install it with sudo apt-get install dos2unix. Then you can convert a file with dos2unix filename.
Using sed: You can use the stream editor for filtering and transforming text, sed, to remove the carriage return characters.
sed -i 's/\r$//' filename

Using awk: awk can also be used to remove carriage return characters.
awk '{ sub("\r$", ""); print }' filename > newfile

Using tr: The tr command can be used to delete carriage return characters.
tr -d '\r' < filename > newfile

Please replace filename with your actual file name, and newfile with the name you want for the output file. Be careful, as these commands will alter the original file (except for the awk and tr examples, which write to a new file). Always make sure to back up your data before performing such operations.