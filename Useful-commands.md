#### golangci-lint
- Create html report from golangci-lint run
  ```
  # create the xsl schema file
  echo '<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"><xsl:template match="/"><html><body><h1>Checkstyle Report</h1><xsl:for-each select="checkstyle/file"><h2><xsl:value-of select="@name"/></h2><table border="1"><tr><th>Line</th><th>Column</th><th>Message</th><th>Severity</th><th>Source</th></tr><xsl:for-each select="error"><tr><td><xsl:value-of select="@line"/></td><td><xsl:value-of select="@column"/></td><td><xsl:value-of select="@message"/></td><td><xsl:value-of select="@severity"/></td><td><xsl:value-of select="@source"/></td></tr></xsl:for-each></table></xsl:for-each></body></html></xsl:template></xsl:stylesheet>' > report.xsl

  # create checkstyle report
  golangci-lint run --out-format=checkstyle:report.xml

  # convert report to html
  xsltproc -o report.html report.xsl report.xml

  # open report.html
  open report.html
  ```

- Create html coverage report
  ```
  go test -v -coverprofile coverage.out ./...
  go tool cover -html coverage.out -o coverage.html
  open coverage.html
  ```

- Fix lints (only autofix linter issues will be fixed, others needs to be fixed manually)
  ```
  golangci-lint run --fix
  ```

- Print all the enabled & disabled linters
  ```
  golangci-lint linters
  ```