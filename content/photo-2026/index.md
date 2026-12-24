---
date: "2026-01-01"
sections:
  - block: markdown
    id: photo
    content:
      title: 📸 Lab Photos 2026
      subtitle: ''
      text: |
        {{< photo_year_selector >}}
        <style>
        .photo-spotlight {
          position: relative;
          min-height: 440px;
          margin: 0 auto 42px;
          overflow: hidden;
          border-radius: 12px;
          border: 1px solid rgba(148, 163, 184, 0.18);
          background: #0b1220;
          box-shadow: 0 10px 28px rgba(2, 6, 23, 0.12);
          isolation: isolate;
        }

        .photo-spotlight img {
          position: absolute;
          inset: 0;
          width: 100%;
          height: 100%;
          object-fit: cover;
          opacity: 0.82;
        }

        .photo-spotlight::after {
          position: absolute;
          inset: 0;
          content: "";
          background:
            linear-gradient(90deg, rgba(2, 6, 23, 0.86), rgba(2, 6, 23, 0.28) 58%, rgba(2, 6, 23, 0.08)),
            linear-gradient(180deg, transparent, rgba(2, 6, 23, 0.58));
          z-index: 1;
        }

        .photo-spotlight__content {
          position: relative;
          z-index: 2;
          max-width: 720px;
          padding: clamp(34px, 7vw, 74px);
          color: #f8fafc;
        }

        .photo-spotlight__eyebrow {
          margin: 0 0 12px;
          color: #f3c6cc;
          font-size: 0.85rem;
          font-weight: 900;
          letter-spacing: 0.08em;
          text-transform: uppercase;
        }

        .photo-spotlight h2 {
          margin: 0 0 14px;
          color: #fff;
          font-size: clamp(2.4rem, 6vw, 5rem);
          line-height: 0.98;
          font-weight: 850;
        }

        .photo-spotlight p {
          max-width: 600px;
          margin: 0;
          color: rgba(226, 232, 240, 0.9);
          font-size: clamp(1rem, 1.8vw, 1.25rem);
          line-height: 1.55;
        }

        .month-block {
          margin: 0 auto 44px;
        }

        .month-title {
          display: flex;
          align-items: center;
          gap: 14px;
          margin: 22px 0 18px;
          color: inherit;
          font-size: clamp(1.35rem, 2.6vw, 2.15rem);
          font-weight: 850;
          line-height: 1.1;
        }

        .month-title::before {
          width: 42px;
          height: 3px;
          border-radius: 999px;
          background: #b21f2f;
          content: "";
        }

        .gallery {
          column-count: 3;
          column-gap: 18px;
          column-fill: balance;
        }

        .image-container {
          position: relative;
          display: inline-block;
          width: 100%;
          margin-bottom: 18px;
          overflow: hidden;
          break-inside: avoid;
          -webkit-column-break-inside: avoid;
          page-break-inside: avoid;
          border: 1px solid rgba(148, 163, 184, 0.18);
          border-radius: 12px;
          background: rgba(15, 23, 42, 0.08);
          box-shadow: 0 6px 18px rgba(15, 23, 42, 0.06);
        }

        .image-container img {
          display: block;
          width: 100%;
          height: auto;
          cursor: pointer;
          transition: transform 0.35s ease, filter 0.35s ease;
        }

        .image-container::after {
          position: absolute;
          inset: 45% 0 0;
          content: "";
          background: linear-gradient(180deg, transparent, rgba(2, 6, 23, 0.74));
          opacity: 0;
          pointer-events: none;
          transition: opacity 0.25s ease;
        }

        .image-container:hover img {
          transform: scale(1.055);
          filter: saturate(1.08) contrast(1.04);
        }

        .image-container:hover::after {
          opacity: 1;
        }

        .caption {
          position: absolute;
          right: 0.9rem;
          bottom: 0.75rem;
          left: 0.9rem;
          z-index: 1;
          color: #fff;
          font-size: 0.92rem;
          font-weight: 800;
          line-height: 1.28;
          opacity: 0;
          transform: translateY(8px);
          transition: opacity 0.22s ease, transform 0.22s ease;
          text-shadow: 0 2px 16px rgba(0, 0, 0, 0.52);
        }

        .image-container:hover .caption {
          opacity: 1;
          transform: translateY(0);
        }

        /* Lightbox 样式 */
        .lightbox {
          display: none;
          position: fixed;
          z-index: 9999;
          left: 0;
          top: 0;
          width: 100%;
          height: 100%;
          background-color: rgba(0,0,0,0.9);
          justify-content: center;
          align-items: center;
          flex-direction: column;
        }

        .lightbox img {
          max-width: 90%;
          max-height: 75%;
          border-radius: 6px;
          transition: transform 0.2s ease;
          transform-origin: center center;
        }

        .lightbox .close,
        .lightbox .prev,
        .lightbox .next,
        .lightbox-toolbar button {
          position: absolute;
          color: white;
          font-size: 28px;
          padding: 8px 10px;
          cursor: pointer;
          user-select: none;
          z-index: 10000;
          background: transparent;
          border: 0;
          line-height: 1;
        }

        .lightbox-toolbar {
          position: absolute;
          top: 20px;
          right: 72px;
          display: flex;
          gap: 8px;
          z-index: 10000;
        }

        .lightbox-toolbar button {
          position: static;
        }

        .lightbox .close {
          top: 20px;
          right: 30px;
        }

        .lightbox .prev {
          top: 50%;
          left: 30px;
          transform: translateY(-50%);
        }

        .lightbox .next {
          top: 50%;
          right: 30px;
          transform: translateY(-50%);
        }

        .lightbox-caption {
          margin-top: 15px;
          color: #fff;
          font-size: 16px;
          text-align: center;
          max-width: 80%;
        }

        @media (max-width: 768px) {
          .photo-spotlight {
            min-height: 380px;
            border-radius: 22px;
          }

          .gallery {
            column-count: 1;
          }

          .caption {
            opacity: 1;
            transform: none;
          }
        }
        </style>


        <section class="photo-spotlight">
          <img src="lab/2026-8-21-lab dinner.jpg" alt="2026 Shen Lab featured moment">
          <div class="photo-spotlight__content">
            <p class="photo-spotlight__eyebrow">Featured Moment</p>
            <h2>2026 in Motion</h2>
            <p>Conference talks, research visits, lab milestones, and the moments around them.</p>
          </div>
        </section>


        <div class="month-block">
          <div class="month-title">December 2026</div>
          <div class="gallery">
            <div class="image-container"><img src="lab/2026-12-08-yuting-wang-passes-qe.png" alt="Yuting WANG and her examination panel on Zoom"><div class="caption">2026/12/08 Yuting WANG passes her PhD Qualifying Examination</div></div>
            <div class="image-container"><img src="lab/2026-12-07-chi-fang-hsu-passes-qe.png" alt="Chi Fang HSU speaking during her qualifying examination on Zoom"><div class="caption">2026/12/07 Chi Fang HSU passes her PhD Qualifying Examination</div></div>
            <div class="image-container"><img src="lab/2026-12-07-xiaotao-shen-talk-tsinghua-shenzhen.jpg" alt="Xiaotao SHEN with colleagues at the Institute of Biopharmaceutical and Health Engineering in Shenzhen"><div class="caption">2026/12/07 Xiaotao SHEN gives a talk at Tsinghua Shenzhen International Graduate School</div></div>
          </div>
        </div>

        <div class="month-block">
          <div class="month-title">November 2026</div>
          <div class="gallery">
            <div class="image-container"><img src="lab/2026-11-30-ruwen-zhou-phd-oral-defense.jpg" alt="Ruwen ZHOU on the day of her PhD oral defense"><div class="caption">2026/11/30 Ruwen ZHOU passed her PhD oral defense</div></div>
            <div class="image-container"><img src="lab/2026-11-26-Jay passed the QE.png" alt="Jiramet (Jay) KINCHAGAWAT celebrates passing his PhD Qualifying Examination"><div class="caption">2026/11/26 Jay passed his PhD Qualifying Examination</div></div>
            <div class="image-container"><img src="lab/2026-11-23-Yi-Chuan first day in the lab as Research fellow.jpeg" alt="Xiaotao Shen and Yi-Chuan WANG outside the lab on her first day"><div class="caption">2026/11/23 Yi-Chuan WANG’s first day as a postdoctoral fellow</div></div>
            <div class="image-container"><img src="lab/2026-11-21-Hyper Interdisciplinary Conference-Yuting Wang oral presentation1.jpeg" alt="2026/11/21 Yuting WANG presenting FeatureMAP at HIC Singapore 2026"><div class="caption">2026/11/21 Yuting WANG presenting FeatureMAP at HIC Singapore 2026</div></div>
            <div class="image-container"><img src="lab/2026-11-21-Hyper Interdisciplinary Conference-Yuting Wang oral presentation2.jpeg" alt="2026/11/21 Yuting WANG giving an oral presentation at HIC Singapore 2026"><div class="caption">2026/11/21 Yuting WANG giving an oral presentation at HIC Singapore 2026</div></div>
            <div class="image-container"><img src="lab/2026-11-21-Hyper Interdisciplinary Conference-Yuting Wang poster presentation1.jpeg" alt="2026/11/21 Yuting WANG discussing the FeatureMAP poster at HIC Singapore 2026"><div class="caption">2026/11/21 Yuting WANG discussing the FeatureMAP poster at HIC Singapore 2026</div></div>
            <div class="image-container"><img src="lab/2026-11-21-Hyper Interdisciplinary Conference-Jay poster presentation1.jpeg" alt="2026/11/21 Jiramet KINCHAGAWAT presenting the scCody poster at HIC Singapore 2026"><div class="caption">2026/11/21 Jiramet KINCHAGAWAT presenting the scCody poster at HIC Singapore 2026</div></div>
            <div class="image-container"><img src="lab/2026-11-21-Hyper Interdisciplinary Conference-Jay poster presentation2.jpeg" alt="2026/11/21 Jiramet KINCHAGAWAT discussing scCody with a conference attendee"><div class="caption">2026/11/21 Jiramet KINCHAGAWAT discussing scCody with a conference attendee</div></div>
            <div class="image-container"><img src="lab/2026-11-17-Xinwei first day in the lab as Research fellow.jpeg" alt="2026/11/17 Welcome Xinwei to Shen Lab as a Research Fellow"><div class="caption">2026/11/17 Welcome Xinwei to Shen Lab as a Research Fellow</div></div>
            <div class="image-container"><img src="lab/2026-11-8-Yijiang got award at Metabolomics 2026 in Shanghai.jpeg" alt="2026/11/8 Yijiang LIU receiving a poster award at Metabolomics 2026, Shanghai"><div class="caption">2026/11/8 Yijiang LIU receiving a poster award at Metabolomics 2026, Shanghai</div></div>
            <div class="image-container"><img src="lab/2026-11-8-Xiaotao Presented at Metabolomics 2026 in Shanghai.jpeg" alt="2026/11/8 Xiaotao SHEN presenting at Metabolomics 2026, Shanghai"><div class="caption">2026/11/8 Xiaotao SHEN presenting at Metabolomics 2026, Shanghai</div></div>
            <div class="image-container"><img src="lab/2026-11-8-Xiaotao Presented at Metabolomics 2026 in Shanghai-2.jpeg" alt="2026/11/8 Xiaotao SHEN presenting at Metabolomics 2026, Shanghai"><div class="caption">2026/11/8 Xiaotao SHEN presenting at Metabolomics 2026, Shanghai</div></div>
            <div class="image-container"><img src="lab/2026-11-7-Yijiang Presented poster at Metabolomics 2026 in Shanghai.jpeg" alt="2026/11/7 Yijiang LIU presenting the FeatureMSEA poster at Metabolomics 2026, Shanghai"><div class="caption">2026/11/7 Yijiang LIU presenting the FeatureMSEA poster at Metabolomics 2026, Shanghai</div></div>
            <div class="image-container"><img src="lab/2026-11-7-Yijiang Presented poster at Metabolomics 2026 in Shanghai-2.jpeg" alt="2026/11/7 Yijiang LIU presenting the FeatureMSEA poster at Metabolomics 2026, Shanghai"><div class="caption">2026/11/7 Yijiang LIU presenting the FeatureMSEA poster at Metabolomics 2026, Shanghai</div></div>
          </div>
        </div>

        <div class="month-block">
          <div class="month-title">October 2026</div>
          <div class="gallery">
            <div class="image-container"><img src="lab/2026-10-2-Prof. Wenfeng Zeng visited Shen lab.jpeg" alt="2026/10/2 Prof. Wenfeng Zeng visited Shen Lab"><div class="caption">2026/10/2 Prof. Wenfeng Zeng visited Shen Lab</div></div>
          </div>
        </div>

        <!-- 9月 -->
        <div class="month-block">
          <div class="month-title">September 2026</div>
          <div class="gallery">
            <div class="image-container"><img src="lab/2026-9-30-Dinner with Mike.jpeg" alt="2026/9/30 Dinner with Mike"><div class="caption">2026/9/30 Dinner with Mike</div></div>
            <div class="image-container"><img src="lab/2026-9-30-Prof. Kun Qian visited Shen lab.jpeg" alt="2026/9/30 Prof. Kun Qian visited Shen Lab"><div class="caption">2026/9/30 Prof. Kun Qian visited Shen Lab</div></div>
            <div class="image-container"><img src="lab/2026-9-30-Yifei presented at HUPO2026.jpeg" alt="2026/9/30 Yifei presented at HUPO 2026"><div class="caption">2026/9/30 Yifei presented at HUPO 2026</div></div>
            <div class="image-container"><img src="lab/2026-9-30-lifespin germany visited SPC.jpeg" alt="2026/9/30 Lifespin Germany visited SPC"><div class="caption">2026/9/30 Lifespin Germany visited SPC</div></div>
            <div class="image-container"><img src="lab/2026-9-29-Feifan presentation at HUPO 2026.jpeg" alt="2026/9/29 Feifan presented at HUPO 2026"><div class="caption">2026/9/29 Feifan presented at HUPO 2026</div></div>
            <div class="image-container"><img src="lab/2026-9-29-Prof Ju-Sheng Zheng visited Shen lab.jpeg" alt="2026/9/29 Prof. Ju-Sheng Zheng visited Shen Lab"><div class="caption">2026/9/29 Prof. Ju-Sheng Zheng visited Shen Lab</div></div>
            <div class="image-container"><img src="lab/2026-9-28-Shen lab at HUPO 2026.jpeg" alt="2026/9/28 Shen Lab at HUPO 2026"><div class="caption">2026/9/28 Shen Lab at HUPO 2026</div></div>
            <div class="image-container"><img src="lab/2026-9-27-Chi Fang presentation.jpeg" alt="2026/9/27 Chi Fang presentation"><div class="caption">2026/9/27 Chi Fang presentation</div></div>
            <div class="image-container"><img src="lab/2026-9-23-Xiaotao presented at AI4science SJTU.jpeg" alt="2026/9/23 Xiaotao presented at AI4Science, SJTU"><div class="caption">2026/9/23 Xiaotao presented at AI4Science, SJTU</div></div>
            <div class="image-container"><img src="lab/2026-9-23-Xiaotao presented at AI4science SJTU2.jpeg" alt="2026/9/23 Xiaotao presented at AI4Science, SJTU (2)"><div class="caption">2026/9/23 Xiaotao presented at AI4Science, SJTU (2)</div></div>
            <div class="image-container"><img src="lab/2026-9-3-Prof. Nick Tellay visited lab.jpg" alt="2026/9/3 Prof. Nick Tellay visited Shen Lab"><div class="caption">2026/9/3 Prof. Nick Tellay visited Shen Lab</div></div>
          </div>
        </div>

        <!-- 7-8月 -->
        <div class="month-block">
          <div class="month-title">July-August 2026</div>
          <div class="gallery">
            <div class="image-container"><img src="lab/2026-8-21-lab group photo.jpg" alt="2026/8/21 Lab group photo"><div class="caption">2026/8/21 Lab group photo</div></div>
            <div class="image-container"><img src="lab/2026-8-21 Ha Lan last day in the lab.jpg" alt="2026/8/21 Ha Lan last day in the lab"><div class="caption">2026/8/21 Ha Lan last day in the lab</div></div>
            <div class="image-container"><img src="lab/2026-8-21-lab dinner.jpg" alt="2026/8/21 Lab dinner"><div class="caption">2026/8/21 Lab dinner</div></div>
            <div class="image-container"><img src="lab/2026-8-18-NTU BOT members and LKC leadership visit SPC.jpg" alt="2026/8/18 NTU BOT members and LKC leadership visit SPC"><div class="caption">2026/8/18 NTU BOT members and LKC leadership visit SPC</div></div>
            <div class="image-container"><img src="lab/2026-8-14-HK medteckX.jpg" alt="2026/8/14 HK MedTechX"><div class="caption">2026/8/14 HK MedTechX</div></div>
            <div class="image-container"><img src="lab/2026-8-8-微生物工程会议.jpg" alt="2026/8/8 Microbial Engineering Conference"><div class="caption">2026/8/8 Microbial Engineering Conference</div></div>
            <div class="image-container"><img src="lab/2026-8-3-HIT-visiting Shen lab.jpg" alt="2026/8/3 HIT visiting Shen Lab"><div class="caption">2026/8/3 HIT visiting Shen Lab</div></div>
            <div class="image-container"><img src="lab/2026-7-23-shanghai-environment health.jpg" alt="2026/7/23 Shanghai environmental health"><div class="caption">2026/7/23 Shanghai environmental health</div></div>
          </div>
        </div>

        <!-- 3-6月 -->
        <div class="month-block">
          <div class="month-title">March-June 2026</div>
          <div class="gallery">
            <div class="image-container"><img src="lab/2026-6-28-visiting-Macao University.jpg" alt="2026/6/28 Visiting Macao University"><div class="caption">2026/6/28 Visiting Macao University</div></div>
            <div class="image-container"><img src="lab/2026-6-26-tianjin genetics conference2.jpg" alt="2026/6/26 Tianjin genetics conference"><div class="caption">2026/6/26 Tianjin genetics conference</div></div>
            <div class="image-container"><img src="lab/2026-6-26-tianjin genetics conference.jpg" alt="2026/6/26 Tianjin genetics conference"><div class="caption">2026/6/26 Tianjin genetics conference</div></div>
            <div class="image-container"><img src="lab/2026-6-19-lab-dinner2.jpg" alt="2026/6/19 Lab dinner"><div class="caption">2026/6/19 Lab dinner</div></div>
            <div class="image-container"><img src="lab/2026-6-19-lab-dinner.jpg" alt="2026/6/19 Lab dinner"><div class="caption">2026/6/19 Lab dinner</div></div>
            <div class="image-container"><img src="lab/2026-6-16-TTSH visting SPC.jpg" alt="2026/6/16 TTSH visiting SPC"><div class="caption">2026/6/16 TTSH visiting SPC</div></div>
            <div class="image-container"><img src="lab/2026-6-1-xiaotao-present-asms.jpeg" alt="2026/6/1 Xiaotao Presented at ASMS2026"><div class="caption">2026/6/1 Xiaotao Presented at ASMS2026</div></div>
            <div class="image-container"><img src="lab/2026-5-30-visit-westlake-fengwen-zhanglab.jpeg" alt="2026/5/30 Xiaotao visited Prof. Wenfeng Zeng's lab@Westlake University"><div class="caption">2026/5/30 Xiaotao visited Prof. Wenfeng Zeng's lab@Westlake University</div></div>
            <div class="image-container"><img src="lab/2026-5-5-yijiang-QE.jpeg" alt="2026/5/5 Yijiang passed the QE!"><div class="caption">2026/5/5 Yijiang passed the QE!</div></div>
            <div class="image-container"><img src="lab/2026-3-23-Ireland.jpeg" alt="2026/3/23 Ireland trip"><div class="caption">2026/3/23 Ireland trip</div></div>
            <div class="image-container"><img src="lab/2026-3-17-chunlei.jpg" alt="2026/3/17 Chunlei last group meeting"><div class="caption">2026/3/17 Chunlei last group meeting</div></div>
          </div>
        </div>

        <!-- 1-2月 -->
        <div class="month-block">
          <div class="month-title">January-February 2026</div>
          <div class="gallery">
            <div class="image-container"><img src="lab/2026-2-19-lucie.jpeg" alt="2026/2/19 Lucie leave the lab"><div class="caption">2026/2/19 Lucie leave the lab</div></div>
            <div class="image-container"><img src="lab/2026-2-5-SPC.jpeg" alt="2026/2/5 SPC lunch"><div class="caption">2026/2/5 SPC lunch</div></div>
            <div class="image-container"><img src="lab/2026-2-1-visit HK.jpeg" alt="2026/2/1 Visit Hong Kong"><div class="caption">2026/2/1 Visit Hong Kong</div></div>
            <div class="image-container"><img src="lab/2026-1-22-Prof. Jun Xia.jpeg" alt="2026/1/22 Prof. Jun Xia (HKUST Guangzhou) visit lab"><div class="caption">2026/1/22 Prof. Jun Xia (HKUST Guangzhou) visit lab</div></div>
            <div class="image-container"><img src="lab/2026-1-19-shaoguang li.jpeg" alt="2026/1/19 Prof. Shaoguang Li leave the lab"><div class="caption">2026/1/19 Prof. Shaoguang Li leave the lab</div></div>
            <div class="image-container"><img src="lab/2026-1-13-Neena Modi.jpeg" alt="2026/1/13 Prof. Neena Modi (Imperial) visit lab"><div class="caption">2026/1/13 Prof. Neena Modi (Imperial) visit lab</div></div>
          </div>
        </div>

        <script>
        document.addEventListener("DOMContentLoaded", function() {
          const images = document.querySelectorAll(".gallery img");

          const lightbox = document.createElement("div");
          lightbox.className = "lightbox";
          lightbox.id = "lightbox";
          lightbox.innerHTML = `
            <div class="lightbox-toolbar">
              <button type="button" class="autoplay" aria-label="Toggle autoplay">▶</button>
              <button type="button" class="zoom-in" aria-label="Zoom in">+</button>
              <button type="button" class="zoom-out" aria-label="Zoom out">-</button>
            </div>
            <button type="button" class="close" aria-label="Close">&times;</button>
            <button type="button" class="prev" aria-label="Previous image">&#10094;</button>
            <img id="lightbox-img" src="" alt="">
            <div class="lightbox-caption" id="lightbox-caption"></div>
            <button type="button" class="next" aria-label="Next image">&#10095;</button>
          `;
          document.body.appendChild(lightbox);

          const lightboxImg = lightbox.querySelector("#lightbox-img");
          const lightboxCaption = lightbox.querySelector("#lightbox-caption");
          const closeBtn = lightbox.querySelector(".close");
          const prevBtn = lightbox.querySelector(".prev");
          const nextBtn = lightbox.querySelector(".next");
          const zoomInBtn = lightbox.querySelector(".zoom-in");
          const zoomOutBtn = lightbox.querySelector(".zoom-out");
          const autoplayBtn = lightbox.querySelector(".autoplay");

          let currentIndex = 0;
          let zoomScale = 1;
          let autoplayTimer = null;

          function applyZoom() {
            lightboxImg.style.transform = `scale(${zoomScale})`;
          }

          function resetZoom() {
            zoomScale = 1;
            applyZoom();
          }

          function showImage() {
            lightboxImg.src = images[currentIndex].src;
            lightboxCaption.textContent = images[currentIndex].alt;
            resetZoom();
          }

          function openLightbox(index) {
            currentIndex = index;
            showImage();
            lightbox.style.display = "flex";
          }

          function stopAutoplay() {
            if (autoplayTimer) {
              clearInterval(autoplayTimer);
              autoplayTimer = null;
            }
            autoplayBtn.textContent = "▶";
          }

          function startAutoplay() {
            stopAutoplay();
            autoplayTimer = setInterval(() => {
              changeImage(1);
            }, 2500);
            autoplayBtn.textContent = "||";
          }

          function toggleAutoplay() {
            if (autoplayTimer) {
              stopAutoplay();
            } else {
              startAutoplay();
            }
          }

          function closeLightbox() {
            stopAutoplay();
            resetZoom();
            lightbox.style.display = "none";
          }

          function changeImage(direction) {
            currentIndex += direction;
            if (currentIndex < 0) currentIndex = images.length - 1;
            if (currentIndex >= images.length) currentIndex = 0;
            showImage();
          }

          function zoomIn() {
            zoomScale = Math.min(3, zoomScale + 0.25);
            applyZoom();
          }

          function zoomOut() {
            zoomScale = Math.max(0.5, zoomScale - 0.25);
            applyZoom();
          }

          images.forEach((img, index) => {
            img.addEventListener("click", () => openLightbox(index));
          });

          closeBtn.addEventListener("click", closeLightbox);
          prevBtn.addEventListener("click", () => changeImage(-1));
          nextBtn.addEventListener("click", () => changeImage(1));
          zoomInBtn.addEventListener("click", zoomIn);
          zoomOutBtn.addEventListener("click", zoomOut);
          autoplayBtn.addEventListener("click", toggleAutoplay);

          lightbox.addEventListener("click", (e) => {
            if (e.target === lightbox) {
              closeLightbox();
            }
          });

          document.addEventListener("keydown", (e) => {
            if (lightbox.style.display === "flex") {
              if (e.key === "ArrowLeft") changeImage(-1);
              if (e.key === "ArrowRight") changeImage(1);
              if (e.key === "Escape") closeLightbox();
              if (e.key === "+" || e.key === "=") zoomIn();
              if (e.key === "-" || e.key === "_") zoomOut();
              if (e.key === "a" || e.key === "A") toggleAutoplay();
            }
          });
        });
        </script>
    design:
      columns: '1'
title: Photos
type: landing
---
