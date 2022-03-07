# Lists contents of directories in a tree-like format
====================================================================

# Install tree 
sudo apt-get install tree

# Listing options
======================================================================

# All files are printed
tree -a 

# List directories only
tree -d 

# prints the full path prefix for each file 
tree -f 

# Max display depth of the directory tree 
tree -L 2
tree -L3

# List only those files that match the wild-card pattern
tree -p "*.txt"

# Do not list the files that match the wild-card pattern
tree -I "*.txt"

# File options
=======================================================================

# Quote the names if the files in double quotes
tree -Q 

# Print the username of the file
tree -u 

# Print the group of the file
tree -g 

# Print the size in bytes of the file 
tree -s 