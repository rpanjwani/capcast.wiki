We only support Google Chrome at this point.

A video conference using CapCast can be setup using 3 simple steps. 

**Step 1:** Open the CapCast Page URL. Currently the Capcast application server is hosted on an EC2 instance on Amazon Web Services. The IP of the server is 54.149.63.219. When the mentioned address is opened on a google chrome browser, the user gets a unique URL which is specific to the room created.

**Step 2:**  Sharing the URL received. The URL received needs to be shared with participants. Hence the “initiator” creates a room and invites participants to the Room. The participants can in turn invite more participants by forwarding the same URL.
Sample Generated URL: http://54.149.63.219/?serverIp=54.148.97.8&roomId=9f63-c672
  
  

![](https://5503d3ed6c97a670b41452db6c13cca6a67d598f.googledrive.com/secure/AAyT6L9DOSrVe4RwuJIT7hGjYNmH_bPgiyO0MHSI_nCd1kJzXjG5mi4pBsaulSYAlGpN9w30kj36wKTzk7KLnniFAYvknXxlwIaW38NFQ2T-UF655kxZhSCaGndWNeZZLQ49Yq2pcNj8jU5GHbLX1dR81JRNGA9_lazFJURWDFDM-Nn1uaryxlVT7dbR9JF08MNqFu9zqeM68KHHwcc50kZMcW8Dv6cUnBezFJt9Zif_iJUJDc_gpGwap9iwemcbp-agCiD6gIl6OEQ5ke8X0yDYQdWTOW6rjxGdODdUdK3e4x6P4VkRUWnEA8yBe49RU6LiGEfwMcw19gJ-JByyOFEQVKh8ignAxIyl6dDWLRh9ctU-WPR3RgdNInLNJliTlkztKxveY1wZS3rAk1GCyc--MEMOAbAMMqENGkKmjJWAPcJzdoh1sieOAk0Rlx0TSu0YzRgpjElZif-Orq5Py9IS7drhebD_vNoInGZ08bUJIfjdgmoYyGROHRFuIxv8YbsYUfeNBv1cc9ZXKUfxtx8C5dI9BTsnaQ==/host/0B-jgUmZjdef_Sk45Q3VFNERDNkU/walkthrough1.png)
  
  

**Step 3:** Open the URL shared. Users who wish to join the conversation, do so by clicking the URL received. It initiates a request to the user to share the microphone and the webcam. Upon accepting the request, the user is ready to take part in the conversation.
  
  
![](https://5503d3ed6c97a670b41452db6c13cca6a67d598f.googledrive.com/secure/AAyT6L9fJbgAEKz82rTtWvbY_FKxUZurijEC6ciK5aAlQYoWl1EjyD2vEXihsqVMKxL_etnP0A_jOpq_XPpN45gI1C8B2rLuANVCrx4j93uiEN75Yl1xH-fX4g0YG53HciHhuZxLMpsuXo1rXeGoaQbqsUShlXJLYPCWZaLiB55dRX2Mbmj8jbQoXyKGG00o9uyW6cwCl1TfWwvQ22j8LBxBV_RdkrcGXbD3wUh5XZqaM-RvW32kFeTeBm43HIOMYPGgVTtEF8U7vMk60YMxmNjePhZeZGO_CwlbpkDnEn8KifA55vJ2y8JVYyNvKCjUYxy3E99TIaIosIetXHuHoz-o9zy7bCFinnyrWN85vYLD6Z24BOd7lECIVWlT06KoZOYMZpW3FajrHlGkYrp-0B0_aEXMV9VuLdD5b_sx6l-jGfTpDfhj524Q-R_7LoiLCQcAiLH6mtsLHs1JTpPdwih80ksyUpPj6wniABfkwF0IaHrlwwsVRzU39oJMC61i9F4yyaqzcsx1D0as4aYKXx1P1qpyFi1j8g==/host/0B-jgUmZjdef_Sk45Q3VFNERDNkU/walkthrough2.png)
  
  
  

The text area on the right contains captions which are received from the participating peers. Currently CapCast supports speech detection in English only. This can be extended to detecting  multiple languages as per the capability of the Google speech engine. Other future enhancements related to captioning are discussed in the Section 7. The next section focuses on laying down the architecture of CapCast.
