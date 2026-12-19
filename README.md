# Awesome-Edge-Image-Optimization

## Top Edge Image Optimization Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on On-the-Fly Image Resizing, Next-Gen Format Transcoding (AVIF, WebP, JPEG XL), Smart Cropping, Edge Media Proxies & High-Speed Codec Libraries*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Image Optimization**. These tools and media servers dynamically resize, crop, compress, watermark, and convert master images into modern formats (AVIF, WebP, JPEG XL) at the CDN edge or origin proxy—dramatically reducing bandwidth consumption, accelerating Largest Contentful Paint (LCP), and delivering responsive device-tailored images via clean URL parameters.

**Examples** include Cloudflare Image Resizing, Cloudinary, Imgix, Uploadcare, ImageKit, Sirv, Fastly Image Optimizer, Akamai Image Manager, TwicPics, and Gumlet (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, ultra-fast `libvips`-powered image proxies (`imgproxy`, `imagin`, `Thumbor`, `IPX`), next-gen image codecs (`libavif`, `libjxl`, `mozjpeg`, `oxipng`), build-time/SSR responsive image pipelines, and self-hosted media asset managers — ideal for frontend performance engineers, CDN architects, DevOps teams, and full-stack developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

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

## Open-Source GitHub Projects

- **[imgproxy](https://github.com)**  
  Flagship, ultra-fast, security-hardened open-source image processing server written in Go and powered by `libvips` for resizing, smart cropping, watermarking, and AVIF/WebP/JXL conversion on the fly.

- **[Thumbor](https://github.com)**  
  Smart, extensible open-source imaging service written in Python featuring OpenCV face/feature-aware smart cropping, dynamic filters, WebP/AVIF negotiation, and pluggable storage/cache backends.

- **[imagin](https://github.com)**  
  Fast, lightweight, single-binary HTTP microservice written in Go and backed by `libvips` for high-throughput on-the-fly image resizing, cropping, rotation, and format conversion.

- **[IPX (UnJS)](https://github.com)**  
  High-performance, self-hosted open-source image optimizer built on `sharp` (`libvips`) designed for modern SSR frameworks (Nuxt, Next.js) and standalone Node.js/Docker edge proxies.

- **[Sharp (`lovell/sharp`)](https://github.com)**  
  Industry-standard Node.js high-speed image processing library built on `libvips` capable of resizing and converting JPEG, PNG, WebP, AVIF, and TIFF images 4x–5x faster than ImageMagick.

- **[libvips](https://github.com)**  
  Demand-driven, horizontally threaded open-source C/C++ image processing library engineered for blazing-fast speed and minimal memory footprint—powering `imgproxy`, `Sharp`, and `imagin`.

- **[Picfit](https://github.com)**  
  Lightweight, open-source image resizing server written in Go supporting S3, GCS, and local storage backends with KV caching (Redis/Memcached) and URL signature protection.

- **[Imageflow (`imazen/imageflow`)](https://github.com)**  
  High-performance, memory-safe open-source image optimization engine and HTTP server written in Rust focusing on superior perceptual compression and security.

- **[Flyimg](https://github.com)**  
  Dockerized open-source image resizing, cropping, and compression microservice powered by `libvips` and `MozJPEG` with Redis caching and S3 integration.

- **[Caddy + Image Processing / Souin Cache](https://github.com)**  
  Modern open-source edge reverse proxy and HTTP/3 web server frequently paired with `imgproxy` or `IPX` and distributed caching middleware for zero-ops edge media delivery.

- **[NGINX (`ngx_http_image_filter_module` & `proxy_cache`)](https://github.com)**  
  Ubiquitous open-source edge web server and caching reverse proxy widely used to cache transformed image derivatives (`proxy_cache`) and perform lightweight on-the-fly resizing.

- **[libavif (AOMedia)](https://github.com)**  
  Portable, open-source reference C implementation for encoding and decoding AV1 Image File Format (AVIF) images with superior compression over JPEG and WebP.

- **[libjxl (JPEG XL Reference Implementation)](https://github.com)**  
  Next-generation open-source image codec supporting lossless JPEG recompression (~20% smaller with zero quality loss), progressive decoding, HDR, and wide color gamut.

- **[libwebp (Google)](https://github.com)**  
  Foundational open-source library and CLI tools (`cwebp`, `dwebp`) for encoding and decoding lossy and lossless WebP images across web and mobile ecosystems.

- **[MozJPEG (Mozilla)](https://github.com)**  
  Improved open-source JPEG encoder engineered by Mozilla to reduce JPEG file sizes by 10%–15% while maintaining full backward compatibility with all legacy browsers.

- **[OxiPNG](https://github.com)**  
  Multithreaded, lossless PNG optimizer written in Rust that strips unnecessary metadata and optimizes DEFLATE compression streams dramatically faster than `OptiPNG`.

- **[Squoosh CLI / `@jsquash` (`jamsinclair/jSquash`)](https://github.com)**  
  WebAssembly-compiled open-source image codecs (AVIF, WebP, JPEG XL, MozJPEG, OxiPNG) enabling client-side and Cloudflare Worker / edge isolate image compression.

- **[Unpic (`ascorbic/unpic-img`)](https://github.com)**  
  Multi-framework open-source responsive image component library (React, Vue, Svelte, Solid, Astro) that automatically generates optimal `srcset` URLs for `imgproxy`, `IPX`, Cloudinary, and Cloudflare.

- **[Caesium Image Compressor](https://github.com)**  
  Cross-platform open-source GUI and CLI batch image compression tool leveraging `libcaesium` (Rust) for lossless and lossy optimization of JPEG, PNG, and WebP assets.

- **[Immich (Self-Hosted Media & Smart Thumbnail Engine)](https://github.com)**  
  High-performance self-hosted photo and video management platform demonstrating scalable multi-resolution thumbnail generation, WebP transcoding, and ML-driven media indexing.

### Additional Strong Open-Source Options

- **[ThumbHash (`evanw/thumbhash`)](https://github.com)** — Ultra-compact (~25 bytes) open-source image placeholder representation encoding aspect ratio, alpha channel, and smooth color gradients for instant zero-CLS loading.
- **[BlurHash (`woltapp/blurhash`)](https://github.com)** — Popular open-source compact string algorithm for generating smooth blurred image previews while full high-resolution assets load over the network.
- **[SVGO](https://github.com)** — Industry-standard Node.js open-source tool for optimizing and minifying vector SVG files by stripping redundant editor metadata and simplifying paths.
- **[Chibisafe / PicApport / Lychee](https://github.com)** — Self-hosted open-source media hosting and photo management platforms with automatic responsive thumbnail generation.
