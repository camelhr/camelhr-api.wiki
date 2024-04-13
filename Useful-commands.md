#### golangci-lint
- Create html report from golangci-lint run
  ```
  #!/bin/bash

  # Define your XSL content
  xsl_content='<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"><xsl:template match="/"><html><body><h1>Checkstyle Report</h1><xsl:for-each select="checkstyle/file"><h2><xsl:value-of select="@name"/></h2><table border="1"><tr><th>Line</th><th>Column</th><th>Message</th><th>Severity</th><th>Source</th></tr><xsl:for-each select="error"><tr><td><xsl:value-of select="@line"/></td><td><xsl:value-of select="@column"/></td><td><xsl:value-of select="@message"/></td><td><xsl:value-of select="@severity"/></td><td><xsl:value-of select="@source"/></td></tr></xsl:for-each></table></xsl:for-each></body></html></xsl:template></xsl:stylesheet>'

  # Create a temporary file
  xsl_file=$(mktemp)

  # Write the XSL content to the temporary file
  echo "$xsl_content" > "$xsl_file"

  golangci-lint run --out-format=checkstyle:report.xml
  xsltproc -o report.html "$xsl_file" report.xml

  # Delete the temporary file
  rm "$xsl_file"
  ```

- Fix lints
  ```
  golangci-lint run --fix
  ```