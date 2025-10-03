<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">

    <xsl:output method="html" indent="yes"/>

    <xsl:template match="whiskies">
        <html>
            <head>
                <title><xsl:value-of select="@list_title"/></title>
                <style>
                    body { font-family: Arial, sans-serif; margin: 20px; }
                    h1 { color: #5D4037; }
                    table { width: 80%; border-collapse: collapse; margin-top: 20px; }
                    th, td { border: 1px solid #ddd; padding: 10px; text-align: left; }
                    th { background-color: #A1887F; color: white; }
                    tr:nth-child(even) { background-color: #f2f2f2; }
                </style>
            </head>
            <body>
                <h1><xsl:value-of select="@list_title"/></h1>

                <table>
                    <thead>
                        <tr>
                            <th>Name</th>
                            <th>Maker</th>
                            <th>Country</th>
                            <th>Price</th>
                            <th>Year</th>
                        </tr>
                    </thead>
                    <tbody>
                        <xsl:apply-templates select="whiskey"/>
                    </tbody>
                </table>
            </body>
        </html>
    </xsl:template>

    <xsl:template match="whiskey">
        <tr>
            <td><xsl:value-of select="name"/></td>
            <td><xsl:value-of select="maker"/></td>
            <td><xsl:value-of select="country"/></td>
            <td>
                <xsl:value-of select="price/@currency"/>
                <xsl:text> </xsl:text>
                <xsl:value-of select="price"/>
            </td>
            <td><xsl:value-of select="year"/></td>
        </tr>
    </xsl:template>

</xsl:stylesheet>