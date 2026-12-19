<div align="center">

![Awesome Edge Image Optimization Banner](assets/banner.svg)

# 🚀 Awesome Edge Image Optimization

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://iiscord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/ishandutta2007/Awesome-Edge-Image-Optimization/pulls)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![GitHub last commit](https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Edge-Image-Optimization?style=flat-square)](https://github.com/ishandutta2007/Awesome-Edge-Image-Optimization/commits/main)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**A Curated List of Edge Image Optimization SaaS Platforms, Self-Hosted Media Proxies, CDN Image Transformers & Next-Gen Codecs (AVIF, WebP, JPEG XL)**  
*Accelerate Largest Contentful Paint (LCP), cut image bandwidth by 40–80%, and deliver responsive, device-tailored media at the CDN edge.*

**Last updated: December 2026**

</div>

---

## 📖 Overview

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Image Optimization**. These tools and media servers dynamically resize, crop, compress, watermark, and convert master images into modern formats (**AVIF**, **WebP**, **JPEG XL**) at the CDN edge or origin proxy—dramatically reducing bandwidth consumption, improving Core Web Vitals (LCP), and delivering responsive device-tailored images via clean URL parameters.

- **☁️ Commercial & SaaS Leaders:** Cloudflare Image Resizing, Cloudinary, Imgix, Uploadcare, ImageKit.io, Sirv, Fastly Image Optimizer, Akamai Image & Video Manager, TwicPics, and Gumlet.
- **🛠️ Open-Source Ecosystem:** Ultra-fast `libvips`-powered image proxies (`imgproxy`, `imaginary`, `Thumbor`, `IPX`, `weserv/images`), next-gen image codecs (`libavif`, `libjxl`, `libwebp`, `mozjpeg`, `oxipng`, `pngquant`), and edge reverse proxies (`Caddy`, `NGINX`).

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Image Optimization & Edge Media Delivery** market is estimated at **$1.5B–$2.5B+ annually** (embedded within the broader $25B+ Content Delivery Network and Digital Asset Management markets), growing steadily as e-commerce, Core Web Vitals (LCP), and AI-driven media workflows demand sub-second visual delivery. The sector is **moderately fragmented**: hyperscale CDN incumbents (Akamai, Cloudflare, Fastly) bundle image transformation into global edge networks, while specialized programmable media SaaS platforms (Cloudinary, Imgix, ImageKit) and high-performance open-source proxies (`imgproxy`, `Thumbor`, `Sharp`) compete on developer experience, AI smart-cropping, and cost efficiency.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Akamai Image & Video Manager](https://akamai.com)** | Automated edge media optimization solution analyzing device viewport, network speed, and perceptual quality to deliver tailored derivative images globally. | Enterprise contracts (bundled with Akamai Ion; custom quote based on GB delivered & transformations) | Free trial available (dynamically provisioned limits via sales/trial onboarding; requires Akamai Ion) | ~$4.21B FY2025 revenue (~$15B–$17B market cap) |
| **[Cloudflare Images & Image Resizing](https://cloudflare.com)** | Global Anycast edge image optimization service transforming, resizing, cropping, and auto-converting images to WebP and AVIF via URL parameters or Cloudflare Workers across 300+ cities. | $5/month for 100,000 stored images + $1/100,000 delivered; Image Transformations: $0.50 per 1,000 unique transformations after free tier | Free Forever: 5,000 unique transformations/month (returns 9422 error when exceeded) | ~$2.17B FY2025 revenue (~$105B–$115B market cap) |
| **[Fastly Image Optimizer (Fastly IO)](https://fastly.com)** | Edge-native image transformation engine running directly on Fastly's global PoPs to resize, crop, recompress, and transcode images with instant surrogate-key purging. | $0.50 per 10,000 requests (100K–10M tier); scales down to $0.01 per 10,000 requests at >5B | Free Forever: 100,000 image requests/month | ~$624M FY2025 revenue (NYSE: FSLY) |
| **[Cloudinary](https://cloudinary.com)** | Comprehensive programmable media platform offering URL-based image transformations, AI-powered smart cropping/background removal, automatic format (`f_auto`) and quality (`q_auto`) selection, and global CDN delivery. | Plus plan starts at $99/month ($89/month billed annually) | Free Forever: 25 credits/month (1 credit = 1,000 transformations, 1 GB storage, or 1 GB bandwidth) | $100M+ ARR (~$2B valuation) |
| **[Imgix](https://imgix.com)** | Real-time image processing and global CDN service optimizing, resizing, and enhancing master images on the fly via expressive query-string APIs. | Starter bundle starts at $25/month (consumption/credit-based) | Free Trial Only: 30-day trial with 100 free credits (no credit card required) | ~$10M–$15M est. ARR ($11.5M total funding) |
| **[Uploadcare](https://uploadcare.com)** | End-to-end file uploading, media processing, and adaptive delivery CDN featuring automatic WebP/AVIF negotiation, face detection cropping, and responsive image widgets. | Pay-as-you-grow / Pro plans start at $20–$66/month | Free Forever: 1,000 operations/month, 1 GB storage, 5 GB bandwidth/month, 500 MB max file size | ~$4M est. ARR (acquired by Tiugo Technologies) |
| **[ImageKit.io](https://imagekit.io)** | Real-time image and video optimization CDN integrating directly with existing S3, GCS, Azure, or HTTP origins to deliver URL-driven resizing, compression, and smart cropping. | Lite plan starts at $9/month + pay-as-you-go overages (Pro starts at $89/month) | Free Forever: 20 GB bandwidth/month, 3 GB storage, 500 video processing units | ~$3.5M–$4M est. revenue (bootstrapped) |
| **[Sirv](https://sirv.com)** | High-speed image CDN and digital asset management platform providing automatic format conversion, lazy-loading responsive images, 360-degree product spins, and deep zoom. | Business plan starts at $19/month (flat rate, ~5 GB storage) | Free Forever: 5,000 new image processing requests/month, 3 users, no custom domains, watermarked spins/zooms | ~$1.4M est. annual revenue (bootstrapped) |
| **[Gumlet](https://gumlet.com)** | Automated image and video optimization CDN offering zero-code responsive resizing, AVIF/WebP delivery, perceptual quality tuning, and multi-CDN routing. | Creator/Starter plans start at $15–$25/month | Free Forever: ~2 GB storage, 100–250 GB streaming bandwidth/month, 1 workspace seat | ~$400K–$500K+ est. ARR ($1.6M seed funding) |
| **[TwicPics](https://twicpics.com)** | Context-aware, real-time responsive image SaaS that automatically detects exact CSS container dimensions and device DPR to serve pixel-perfect media assets. | Entry/Basic plans start at $19/month (usage-based) | Free Forever: 3 GB optimized CDN bandwidth/month | ~$455K est. ARR ($1.4M–$1.9M total funding) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub stars (descending):*

- **[Caddy](https://github.com/caddyserver/caddy)** [![GitHub stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers)  
  Modern open-source edge reverse proxy and HTTP/3 web server frequently paired with `imgproxy` or `IPX` and distributed caching middleware (e.g., Souin) for zero-ops edge media delivery.

- **[NGINX](https://github.com/nginx/nginx)** [![GitHub stars](https://img.shields.io/github/stars/nginx/nginx?style=social&color=white)](https://github.com/nginx/nginx/stargazers)  
  Ubiquitous open-source edge web server and caching reverse proxy widely used to cache transformed image derivatives (`proxy_cache`) and perform lightweight on-the-fly resizing (`ngx_http_image_filter_module`).

- **[Sharp (`lovell/sharp`)](https://github.com/lovell/sharp)** [![GitHub stars](https://img.shields.io/github/stars/lovell/sharp?style=social&color=white)](https://github.com/lovell/sharp/stargazers)  
  Industry-standard Node.js high-speed image processing library built on `libvips` capable of resizing and converting JPEG, PNG, WebP, AVIF, and TIFF images 4x–5x faster than ImageMagick.

- **[Squoosh](https://github.com/GoogleChromeLabs/squoosh)** [![GitHub stars](https://img.shields.io/github/stars/GoogleChromeLabs/squoosh?style=social&color=white)](https://github.com/GoogleChromeLabs/squoosh/stargazers)  
  Open-source image compression web app and codec comparison toolkit by Google Chrome Labs supporting WebP, AVIF, MozJPEG, OxiPNG, and JPEG XL in-browser via WebAssembly.

- **[libvips](https://github.com/libvips/libvips)** [![GitHub stars](https://img.shields.io/github/stars/libvips/libvips?style=social&color=white)](https://github.com/libvips/libvips/stargazers)  
  Demand-driven, horizontally threaded open-source C/C++ image processing library engineered for blazing-fast speed and minimal memory footprint—powering `imgproxy`, `Sharp`, and `imaginary`.

- **[imgproxy](https://github.com/imgproxy/imgproxy)** [![GitHub stars](https://img.shields.io/github/stars/imgproxy/imgproxy?style=social&color=white)](https://github.com/imgproxy/imgproxy/stargazers)  
  Flagship, ultra-fast, security-hardened open-source image processing server written in Go and powered by `libvips` for resizing, smart cropping, watermarking, and AVIF/WebP/JXL conversion on the fly.

- **[Thumbor](https://github.com/thumbor/thumbor)** [![GitHub stars](https://img.shields.io/github/stars/thumbor/thumbor?style=social&color=white)](https://github.com/thumbor/thumbor/stargazers)  
  Smart, extensible open-source imaging service written in Python featuring OpenCV face/feature-aware smart cropping, dynamic filters, WebP/AVIF negotiation, and pluggable storage/cache backends.

- **[imaginary (`h2non/imaginary`)](https://github.com/h2non/imaginary)** [![GitHub stars](https://img.shields.io/github/stars/h2non/imaginary?style=social&color=white)](https://github.com/h2non/imaginary/stargazers)  
  Fast, lightweight, single-binary HTTP microservice written in Go and backed by `libvips` for high-throughput on-the-fly image resizing, cropping, rotation, and format conversion.

- **[pngquant](https://github.com/kornelski/pngquant)** [![GitHub stars](https://img.shields.io/github/stars/kornelski/pngquant?style=social&color=white)](https://github.com/kornelski/pngquant/stargazers)  
  Lossy PNG compressor that reduces PNG file sizes by up to 70% while preserving full alpha transparency and compatibility across all browsers.

- **[MozJPEG (Mozilla)](https://github.com/mozilla/mozjpeg)** [![GitHub stars](https://img.shields.io/github/stars/mozilla/mozjpeg?style=social&color=white)](https://github.com/mozilla/mozjpeg/stargazers)  
  Improved open-source JPEG encoder engineered by Mozilla to reduce JPEG file sizes by 10%–15% while maintaining full backward compatibility with all legacy browsers.

- **[Imageflow (`imazen/imageflow`)](https://github.com/imazen/imageflow)** [![GitHub stars](https://img.shields.io/github/stars/imazen/imageflow?style=social&color=white)](https://github.com/imazen/imageflow/stargazers)  
  High-performance, memory-safe open-source image optimization engine and HTTP server written in Rust focusing on superior perceptual compression and security.

- **[OxiPNG](https://github.com/shssoichiro/oxipng)** [![GitHub stars](https://img.shields.io/github/stars/shssoichiro/oxipng?style=social&color=white)](https://github.com/shssoichiro/oxipng/stargazers)  
  Multithreaded lossless PNG/APNG optimizer written in Rust, designed as a faster, safer drop-in replacement for OptiPNG.

- **[imageproxy (`willnorris/imageproxy`)](https://github.com/willnorris/imageproxy)** [![GitHub stars](https://img.shields.io/github/stars/willnorris/imageproxy?style=social&color=white)](https://github.com/willnorris/imageproxy/stargazers)  
  Lightweight, caching image proxy written in Go supporting on-the-fly resizing, cropping, rotation, and pluggable cache backends (in-memory, disk, S3, GCS).

- **[libjxl (JPEG XL Reference Implementation)](https://github.com/libjxl/libjxl)** [![GitHub stars](https://img.shields.io/github/stars/libjxl/libjxl?style=social&color=white)](https://github.com/libjxl/libjxl/stargazers)  
  Next-generation open-source image codec supporting lossless JPEG recompression (~20% smaller with zero quality loss), progressive decoding, HDR, and wide color gamut.

- **[weserv/images](https://github.com/weserv/images)** [![GitHub stars](https://img.shields.io/github/stars/weserv/images?style=social&color=white)](https://github.com/weserv/images/stargazers)  
  Open-source image cache and resize proxy powered by `libvips` and NGINX/LuaJIT, offering high-throughput URL-based transformations and global CDN compatibility.

- **[IPX (UnJS)](https://github.com/unjs/ipx)** [![GitHub stars](https://img.shields.io/github/stars/unjs/ipx?style=social&color=white)](https://github.com/unjs/ipx/stargazers)  
  High-performance, self-hosted open-source image optimizer built on `sharp` (`libvips`) designed for modern SSR frameworks (Nuxt, Next.js) and standalone Node.js/Docker edge proxies.

- **[libwebp (Google)](https://github.com/webmproject/libwebp)** [![GitHub stars](https://img.shields.io/github/stars/webmproject/libwebp?style=social&color=white)](https://github.com/webmproject/libwebp/stargazers)  
  Foundational open-source library and CLI tools (`cwebp`, `dwebp`) for encoding and decoding lossy and lossless WebP images across web and mobile ecosystems.

- **[Picfit](https://github.com/thoas/picfit)** [![GitHub stars](https://img.shields.io/github/stars/thoas/picfit?style=social&color=white)](https://github.com/thoas/picfit/stargazers)  
  Lightweight, open-source image resizing server written in Go supporting S3, GCS, and local storage backends with KV caching (Redis/Memcached) and URL signature protection.

- **[libavif (AOMedia)](https://github.com/AOMediaCodec/libavif)** [![GitHub stars](https://img.shields.io/github/stars/AOMediaCodec/libavif?style=social&color=white)](https://github.com/AOMediaCodec/libavif/stargazers)  
  Portable, open-source reference C implementation for encoding and decoding AV1 Image File Format (AVIF) images with superior compression over JPEG and WebP.

- **[Flyimg](https://github.com/flyimg/flyimg)** [![GitHub stars](https://img.shields.io/github/stars/flyimg/flyimg?style=social&color=white)](https://github.com/flyimg/flyimg/stargazers)  
  Dockerized open-source image resizing, cropping, and compression microservice powered by `libvips` and `MozJPEG` with Redis caching and S3 integration.

---

## 🤝 How to Contribute

Contributions are welcome! Whether you want to add a new edge image proxy, update pricing/benchmarks, or fix a typo:
1. Fork this repository.
2. Create a new branch (`git checkout -b add-new-tool`).
3. Keep descriptions factual, include official links, and follow the existing table/list format.
4. Open a Pull Request!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Image-Optimization&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Image-Optimization&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge Image Optimization**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your team and community
- ☕ **[Buying me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

Pricing, free tier limits, and company revenue/valuation figures are compiled from publicly available sources and vendor documentation as of December 2026 and are subject to change. Always verify current terms directly with the respective provider.
