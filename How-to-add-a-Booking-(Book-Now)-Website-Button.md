1. On the displays.xml file, search for `id="TOPGENERIC"` which will take you into the product details section, and the item you are looking for is <item name="bookonline" /> . This is the tag needed to pulling in the booking website from the DMS
2. Add a class called "BookingWebsiteLink" around the item like so:

`
<item name="customhtml">
      <![CDATA[<div class="BookingWebsiteLink">]]>
 </item>
 <item name="bookonline"/>
 <item name="customhtml"><![CDATA[</div>]]></item>
`

3. Copy and paste the previous code block into all listing levels of the `id="tabWebsiteBookNow"` section of the site’s displays.xml file
> Most likely, we will want it to display on the rightTopCol element
4. On the DMS, search for an test product, and click on it
5. On the Product Details tab > Booking Website field, enter a url. It can be anything, for example: https://www.simplevieweurope.com/, then click Save
6. On the Channels tab, click in Actions > Add Channel, and add the one you’re working on, for example: the Visit Bristol channel
7. Set the channel to Basic listing level and then click Save
8. Style the button inside the ProductDetailHeader.less file, and test it goes to the url provided on the DMS, by applying `display: none;` to the `class="BookingWebsiteLink"` , and creating a new class we’ll call with JS afterwards, like so:

`&.BookingWebsiteLinkShow {
  display: inline-block;
}`

9. Finally, on the ProductDetail.js file add an else if statement in this case, to check if the booking form is present, then show the button, like so:

`function RightColStickyitems() {
  if (!$('div.bookingAvailabilityCalendar > form').length == 0) {
    $('div.BookingInfoLink').addClass('BookingInfoLinkShow');
  }
//   (Your initials) - Adding BookingWebsiteLinkShow class to show the Book Now button when polling isn't available
  else if ($('div.bookingAvailabilityCalendar > form').length == 0) {
    $('div.BookingWebsiteLink').addClass('BookingWebsiteLinkShow');
  }
}`

10. After testing your button and checking it works properly, make sure to remove the test product you created