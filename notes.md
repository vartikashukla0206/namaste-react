A CDN (Content Delivery Network) is a system of distributed servers that deliver your website’s content (like images, videos, CSS, JS files) to users from the nearest location, so it loads faster. 



### Why CDN is used
1. Faster website loading 
2. Reduces load on your main server
3. Improves user experience
4. Helps handle high traffic
5. Adds security (like DDoS protection) 

A CDN is a network of servers that delivers content to users from the nearest location to improve speed and performance.  


### when react build 
we want to manipulate our dom using javascript.  


// we can do pass as many childs as we want inside parent 

React.createElement(
  "parent",
  { props },
  React.createElement(
    "child",
    { props },
    React.createElement("grandchild")
  )
)