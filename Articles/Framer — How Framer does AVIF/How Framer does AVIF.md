 https://www.framer.com/blog/introducing-avif-support/
# How Framer Adopted AVIF (Without Hurting Page Speed)

As web engineers, we are constantly hunting for ways to trim kilobytes off our pages. Images are usually the biggest offenders when it comes to page bloat. Recently, Framer rolled out support for **AVIF**, a modern image format that makes images about 20% smaller than WebP while keeping them remarkably sharp.

On paper, switching to AVIF sounds like a no-brainer. But in engineering, every optimization comes with a trade-off. For us, that trade-off was **CPU time**.

Here is the story of the bottleneck we hit, and the simple cache header trick we used to bypass it without over-engineering our infrastructure.

## The Bottleneck: AVIF is Slow to Compress

At Framer, we optimize images "on the fly." When a user requests an image for the very first time, our backend resizes and compresses it, delivers it to the user, and then caches it on our Content Delivery Network (CDN) so the _next_ person gets it instantly.

With WebP, this initial compression takes about 100 to 300 milliseconds. It’s a tiny hiccup, but acceptable.

With AVIF, however, the encoding process is incredibly heavy. That 300ms jump skyrocketed to **1 to 2 seconds**.

To a human, two seconds feels short. But in web performance, it’s an eternity. If an uncached image takes two seconds to load, the user experiences a jarring layout shift or a blank space. Even though our CDN cache hit rate is 98%, leaving that remaining 2% of users with a multi-second delay was a compromise we weren't willing to make.

## The Traditional (Complex) Approach

If you asked a room of engineers how to solve this, the standard answer would be to build an asynchronous background queue:

1. User requests an image.
    
2. Server quickly gives them a WebP version.
    
3. Server kicks off a background worker job to compress the AVIF version.
    
4. Once done, save the AVIF version to the database and update the CDN.
    

While this works, it adds a massive amount of moving parts: message queues, database states, background workers, and cache-invalidation logic. More code means more surface area for bugs. We wanted something simpler.

## The Elegant Solution: `stale-while-revalidate`

Instead of changing our infrastructure, we decided to solve this at the networking layer using a built-in HTTP header capability: `stale-while-revalidate`.

This header tells the CDN: _"Hey, if you have an expired version of this file, go ahead and show it to the user immediately so they don't have to wait. Meanwhile, fetch the fresh version in the background and update your cache for next time."_

Here is exactly how our 3-step handshake works:

### 1. The First Request (Fast & Safe)

When an image is requested for the very first time, we don't even try to make an AVIF. We instantly compress it to **WebP** (which takes less than 300ms) and serve it. However, we send it with a unique cache configuration: `Cache-Control: max-age=0, stale-while-revalidate=31536000`

### 2. The Immediate Trigger

Because `max-age=0` is set, the CDN marks that WebP image as "expired" the exact millisecond it receives it. This immediately prompts the CDN to trigger a second background request to our servers to look for a "fresher" version.

### 3. The Silent AVIF Upgrade

While the user is happily looking at the fast-loaded WebP image, the CDN is talking to our backend in the background. Our server recognizes this is the second request (using the standard `If-None-Match` HTTP header).

Now, our server takes its time (the full 1–2 seconds) to generate the highly optimized **AVIF** image. Because this happens silently in the background, the user experiences zero lag. Once the AVIF is ready, we hand it to the CDN with a long cache lifetime (`max-age=31536000`). From that point forward, everyone gets the hyper-fast AVIF.

## Knowing When to Say "No" to AVIF

As engineers, we must also recognize the limits of our tools. AVIF is great, but we purposefully opt out of it in two scenarios:

1. **Lossless Images:** AVIF’s lossless compression isn't entirely perfect and actually yields larger file sizes than WebP. For crisp graphics that require zero quality loss, we stick to WebP.
    
2. **Animated Images:** Our current image processing libraries don’t fully support animated AVIFs yet, so GIFs and animated graphics remain WebP.
    

## The Takeaway

By leveraging existing HTTP specifications instead of spinning up new server infrastructure, we achieved a 20% reduction in image sizes across Framer without adding architectural complexity.

The best code is the code you didn't have to write. By trusting our network headers, we kept our stack lean, fast, and bug-free.


sequenceDiagram
    autonumber
    User->>CDN: Wants Image
    CDN->>Server: First time fetch
    Server-->>CDN: Fast WebP (Expires instantly: max-age=0)
    CDN-->>User: Show WebP instantly!
    
    Note over CDN,Server: In the Background
    CDN->>Server: "Hey, that WebP expired. Got anything newer?"
    Note over Server: Server takes 2 seconds to make the heavy AVIF
    Server-->>CDN: High-quality AVIF (Cache for 1 year)



What is the Cache-Control? 
What is the CDN? 
How stale-while-revalidate works? 
What is the Cache hit and Cache miss? 