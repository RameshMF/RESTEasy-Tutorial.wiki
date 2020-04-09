In this article, we'll focus on how to encode/decode the URL or form data so that it adheres to the spec and transmits over the network correctly.

Java provides URLEncoder and URLDecoder class to encode and decode  URL or form data.

A URLEncoder is a Utility class for HTML form encoding. This class contains static methods for converting a String to the application/x-www-form-urlencoded MIMEformat.

The URLEncoder utility class provides a encode() method which translates a string into application/x-www-form-urlencoded format using a specific encoding scheme. This method uses the supplied encoding scheme to obtain the bytes for unsafe characters.

The URLEncoder implements the HTML Specifications for how to encode URLs in HTML forms. URLEncoder class contains static methods for converting a String to the application/x-www-form-urlencoded MIME format.

Example: Forms submitted with application/x-www-form-urlencoded content type must be encoded as follows:

Control names and values are escaped. Space characters are replaced by `+'

In this article, I show you how to replace '+' with '%20'.

# Encode and Decode Utility Methods
```java
package com.java.tutorials.string;

import java.io.IOException;
import java.io.UnsupportedEncodingException;
import java.net.URLDecoder;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;

public class EncodeDecodeURL {

	private static final String PLUS = "+";
	private static final String ENCODE_CHAR = "%20";

	public static void main(String[] args) throws IOException {
		String query = "hello java guides";
		String encode = encodeValue(query);
		System.out.println(encode);
		String decode = decodeValue(encode);
		System.out.println(decode);

	}

	private static String encodeValue(String value) {
		String encode = null;
		try {
			encode = URLEncoder.encode(value, StandardCharsets.UTF_8.toString()).replace(PLUS, ENCODE_CHAR);
		} catch (UnsupportedEncodingException e) {
		}
		return encode;
	}

	private static String decodeValue(String value) {
		String decode = null;
		try {
			decode = URLDecoder.decode(value, StandardCharsets.UTF_8.toString());
		} catch (UnsupportedEncodingException e) {
		}
		return decode;
	}
}
```
Output:
```
hello%20java%20guides
hello java guides
```


 

