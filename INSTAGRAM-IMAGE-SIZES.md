# Instagram image sizes and ratios

For most feed posts and carousels, use **1080 × 1350 pixels (4:5)**. For profile grids, use **1080 × 1440 (3:4)**. For Stories and Reels covers, use **1080 × 1920 (9:16)**.

Last checked: 20 December 2026. Instagram changes these details from time to time.

## Size chart

| Use | Ratio | Pixels |
|---|---|---|
| Portrait post or carousel | 4:5 | 1080 × 1350 |
| Tall portrait post, profile grid tile | 3:4 | 1080 × 1440 |
| Square post or carousel | 1:1 | 1080 × 1080 |
| Landscape post or carousel | 1.91:1 | 1080 × 566 |
| Story, Reels cover | 9:16 | 1080 × 1920 |

## Which ratio should I use?

- **4:5** fills much of the screen and is accepted both in the app and by tools that publish through Meta's API.
- **3:4** is taller and matches the profile preview. Meta's API documentation lists 4:5 as its tallest feed image, so a scheduling tool may reject or crop 3:4.
- **1:1** suits symmetrical images and products.
- **1.91:1** suits a single landscape photo, though it looks small on a phone. [Splitting the photo](INSTAGRAM-PANORAMA-GUIDE.md) shows it larger.

## How does the profile grid crop posts?

Profile previews are 3:4. A 4:5 post is slightly wider than that, so a 1080 × 1350 image loses about 34 pixels on each side in the preview. The full post is unaffected. Keep text and faces clear of the edges.

## Do all carousel slides need the same ratio?

Using one ratio is the reliable choice, and a seamless split depends on it. Meta's documentation says that carousel images published through its API are cropped to match the first image.

## What happens if my image is larger than 1080 pixels?

Instagram scales large images down, so extra width does no harm. Small images are the bigger problem. See the [image quality guide](IMAGE-QUALITY-GUIDE.md).

## Sources

- Meta for Developers: [content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing/) and [media specifications](https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media)
- Instagram Help Center: [image resolution of photos you share](https://help.instagram.com/1631821640426723)
- Buffer: [Instagram image size guide](https://buffer.com/resources/instagram-image-size/), for the 3:4 profile grid and recommended pixel sizes

---

**License:** © 2026 LAB64 LLC. The text of this guide is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). If you reuse or translate it, link to the license, say if you changed it, and credit it as: "Instagram image sizes and ratios" by LAB64 LLC ([PanoCut](https://panocut.com/)), CC BY 4.0. The PanoCut app, name and logos are [not covered](LICENSE).
