# Module-8-Final

# Scanner
  This project is a python commmand-line tool that scans files for hardcoded secrets such as:
    # API keys
    # Passwords
    # Tokens
    # Private keys
The tool uses regular expressions (regex) to detect common secret patterns and prints a detailed report showing:
  The file where the secter was found
  the line number
  the type of secret detected
  the matched string

# Features
  Accepts a file or directory path as input
  Recursively scans all files in a directory
  Uses regex to detect common secret patterns
  Logging included for debugging and auditing
