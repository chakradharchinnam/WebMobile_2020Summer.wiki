                                                                         # Earthquake Alerts

We need to create an Earth quake alerts detection app. So we were given a source code and asked to modify things in it. Here are  the things i've changed.

This is the front page with xml file
![](https://github.com/chakradharchinnam/WebMobile_2020Summer/blob/master/Mobile%20ICP3/Documentation/1.JPG)
1.Created a URL from the requestUrl string and make a GET request to it.
2. Made in such a way that read from the Url Connection and store it as a string(jsonResponse).
![](https://github.com/chakradharchinnam/WebMobile_2020Summer/blob/master/Mobile%20ICP3/Documentation/2.JPG)
3. Parsed the jsonResponse string obtained in step 2 above into JSONObject to extract the values of
   "mag","place","time","url"for every earth quake and create corresponding Earthquake objects with them.
    Added each earthquake object to the list(earthquakes) and return it.
![](https://github.com/chakradharchinnam/WebMobile_2020Summer/blob/master/Mobile%20ICP3/Documentation/2.1.JPG)

4. Created a new intent to view the earthquake URI and sent the intent to launch a new activity
![](https://github.com/chakradharchinnam/WebMobile_2020Summer/blob/master/Mobile%20ICP3/Documentation/3.JPG)

5. Need to add internet permission
![](https://github.com/chakradharchinnam/WebMobile_2020Summer/blob/master/Mobile%20ICP3/Documentation/4.JPG)

Outputs:
![](https://github.com/chakradharchinnam/WebMobile_2020Summer/blob/master/Mobile%20ICP3/Documentation/Output1.JPG)
![](https://github.com/chakradharchinnam/WebMobile_2020Summer/blob/master/Mobile%20ICP3/Documentation/Output2.JPG)







