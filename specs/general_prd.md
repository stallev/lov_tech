# Technical Specification: Manipulator Rental Website
## Project Overview

**Project Name:** Scania Manipulator Rental Landing Page  
**Client:** Individual Entrepreneur Dolbun Georgy Nikolaevich  
**Location:** Mogilev, Belarus  
**Target Audience:** Russian-speaking residents of Belarus (Mogilev region)  
**Project Type:** High-conversion single-page website (Landing Page)

## 1. Business Requirements

### 1.1 Business Information
- **Business Name:** Аренда манипулятора Scania в Могилеве
- **UNP:** 791409173
- **Contact Phone:** +375 (33) 662-24-41
- **Email:** georgdolbun@gmail.com
- **Website:** https://www.mogspec.by
- **Operating Hours:** 24/7
- **Service Radius:** 50 km from Mogilev
- **Rating:** 5.0/5.0 (100 reviews)

### 1.2 Equipment Specifications
- **Brand:** Scania
- **Platform Capacity:** 10 tons
- **Crane Capacity:** 4 tons
- **Platform Dimensions:** 5m x 2.45m
- **Crane Reach:** 7 meters
- **Max Reach Capacity:** 1,000 kg

### 1.3 Key Business Advantages
- Fast delivery: 1-2 hours
- 24/7 availability
- Experienced operator included
- Fixed tariff
- Service coverage: Mogilev + 50 km radius
- Perfect 5.0 rating

## 2. Technical Stack

### 2.1 Core Technologies
- **HTML5:** Semantic markup, accessibility standards
- **CSS3:** Modern styling, animations, gradients, transforms
- **Vanilla JavaScript:** No frameworks, lightweight, fast loading

### 2.2 External Resources (CDN only)
- Google Fonts (Montserrat, Roboto, or similar professional fonts)
- Font Awesome or similar icon library (optional, via CDN)
- No external JavaScript libraries required

### 2.3 Development Environment
- **Platform:** Replit
- **Browser Compatibility:** Chrome, Firefox, Safari, Edge (last 2 versions)
- **Mobile Compatibility:** iOS Safari, Chrome Mobile

## 3. Design Requirements

### 3.1 Design Philosophy
**CRITICAL:** The website must look like a million dollars with a "WOW effect"
- Premium, modern, cutting-edge design
- NOT generic or template-like
- High visual impact
- Professional and trustworthy
- Industry-specific aesthetic

### 3.2 Color Scheme
Based on industry best practices for heavy machinery/construction:
- **Primary:** Deep orange/amber (#FF6B00, #FF8C00) - represents machinery, construction
- **Secondary:** Dark blue/navy (#1A2332, #2C3E50) - professionalism, reliability
- **Accent:** Bright yellow (#FFD700) - attention, urgency
- **Neutrals:** White (#FFFFFF), light gray (#F5F5F5), dark gray (#333333)
- **Success:** Green (#28A745) for CTAs and positive elements

### 3.3 Typography
- **Headings:** Bold, modern sans-serif (e.g., Montserrat Bold, 700-800 weight)
- **Body Text:** Clean, readable sans-serif (e.g., Roboto, 400-500 weight)
- **Sizes:** Responsive typography scaling
  - H1: 48-72px (desktop), 32-48px (mobile)
  - H2: 36-48px (desktop), 28-36px (mobile)
  - Body: 16-18px (minimum for readability)

### 3.4 Visual Elements
- High-quality imagery (manipulator/crane photos)
- Subtle animations and micro-interactions
- Gradient backgrounds
- Modern card designs with shadows
- Icon usage for features
- Video background option for hero section

## 4. Website Structure

### 4.1 Single-Page Sections (in order)

1. **Hero Section**
   - Full-screen impact section
   - Headline: "Аренда манипулятора Scania в Могилеве"
   - Subheadline: "Подача 1-2 часа • 24/7 • Опытный водитель"
   - Primary CTA: "Заказать манипулятор"
   - Phone number (clickable)
   - Background: High-impact image or video of Scania manipulator
   - Trust badge: 5.0 rating, 100 reviews

2. **Key Benefits Section**
   - 6 core advantages in card format
   - Icons + short descriptions
   - Benefits: 24/7, fast delivery, experienced operator, fixed rate, 50km radius, high rating

3. **Technical Specifications**
   - Scania manipulator specs in visual format
   - Capacity charts or infographics
   - Platform: 10 tons, 5m x 2.45m
   - Crane: 4 tons, 7m reach
   - Professional presentation

4. **Services/Use Cases**
   - When to rent a manipulator
   - Common applications (construction, cargo, equipment moving)
   - Photo gallery or icon-based showcase

5. **Pricing Section**
   - Transparent pricing information
   - Fixed rate mention
   - CTA: "Узнать точную стоимость"
   - Emphasized value proposition

6. **Service Area**
   - Map showing Mogilev + 50km radius
   - Text: "Могилев и область (50 км радиус)"
   - Embedded map or styled map image

7. **Social Proof**
   - 5.0/5.0 rating highlighted
   - "100 довольных клиентов"
   - Testimonial snippets (2-3 quotes)
   - Trust indicators

8. **Call Process (How It Works)**
   - 3-4 step process
   - Visual timeline or numbered steps
   - "Звонок → Расчет → Подача 1-2 часа → Работа"

9. **Contact Section**
   - Large, prominent phone number
   - Click-to-call button (tel: link)
   - Email address
   - Contact form (optional)
   - Working hours: 24/7
   - Address: ул. Малая Гражданская, д. 60а, Могилев

10. **Footer**
    - Business information (IP name, UNP)
    - Payment details (bank account)
    - Copyright
    - Social links (if applicable)
    - Secondary navigation

## 5. Performance Requirements

### 5.1 Core Web Vitals Targets
- **LCP (Largest Contentful Paint):** < 2.5s
- **FID (First Input Delay):** < 100ms
- **CLS (Cumulative Layout Shift):** < 0.1
- **TTFB (Time to First Byte):** < 600ms

### 5.2 Optimization Strategies
- Minimize HTTP requests
- Inline critical CSS
- Defer non-critical JavaScript
- Optimize images (WebP format, lazy loading)
- Compress assets (gzip/brotli)
- Use CSS animations over JavaScript when possible
- Avoid layout shifts (set width/height for images)
- Preload critical resources

### 5.3 Image Optimization
- Use modern formats: WebP with JPEG fallback
- Implement responsive images (srcset)
- Lazy loading for below-fold images
- Compress images: 80-85% quality
- Use appropriate dimensions (no oversized images)

## 6. Conversion Optimization (CRO)

### 6.1 Call-to-Action Strategy
- **Primary CTA:** "Заказать манипулятор" / "Позвонить сейчас"
- **CTA Placement:** 
  - Hero section (above fold)
  - Floating button (sticky on scroll)
  - After benefits section
  - After pricing section
  - Before footer

### 6.2 Conversion Elements
- Click-to-call phone links (`tel:+375336622441`)
- WhatsApp/Telegram links (if applicable)
- Form with minimal fields (name, phone, service type)
- Urgency indicators ("Звоните сейчас!", "Работаем 24/7")
- Trust signals throughout

### 6.3 Psychological Triggers
- Social proof (reviews, rating)
- Scarcity/urgency (limited availability mentions)
- Authority (1 year experience, professional equipment)
- Clear value proposition
- Risk reduction (fixed rates, transparent pricing)

## 7. SEO Requirements

### 7.1 On-Page SEO
- **Title Tag:** "Аренда манипулятора Scania в Могилеве | Круглосуточно | Подача 1-2 часа"
- **Meta Description:** "Профессиональная аренда манипулятора Scania в Могилеве. Грузоподъемность 10 тонн, стрела 4 тонны. Подача 1-2 часа. Работаем 24/7. ☎ +375 33 662-24-41"
- **H1:** "Аренда манипулятора Scania в Могилеве"
- Proper heading hierarchy (H1 > H2 > H3)
- Alt text for all images
- Semantic HTML5 tags

### 7.2 Local SEO
- Schema.org markup (LocalBusiness)
- Address markup
- Phone number markup
- Operating hours markup
- Service area markup
- Aggregate rating markup

### 7.3 Keywords (Primary)
- аренда манипулятора Могилев
- манипулятор Могилев
- заказать манипулятор Могилев
- услуги манипулятора Могилев
- манипулятор Scania аренда

### 7.4 Technical SEO
- Clean URL structure
- Fast loading speed
- Mobile-friendly (responsive)
- Proper canonical tags
- robots.txt
- sitemap.xml (if multi-page in future)
- Open Graph tags for social sharing

## 8. Responsive Design

### 8.1 Breakpoints
- **Mobile:** 320px - 767px
- **Tablet:** 768px - 1024px
- **Desktop:** 1025px - 1920px
- **Large Desktop:** 1921px+

### 8.2 Mobile-First Approach
- Design for mobile first, enhance for desktop
- Touch-friendly buttons (min 44x44px)
- Readable font sizes (16px minimum)
- Simplified navigation on mobile
- Hamburger menu if needed (or single-page scroll)

### 8.3 Responsive Images
- Use srcset for different screen sizes
- Art direction for mobile vs desktop
- Lazy loading for performance

## 9. Accessibility (WCAG 2.1 Level AA)

- Semantic HTML structure
- Proper heading hierarchy
- Alt text for images
- ARIA labels where necessary
- Keyboard navigation support
- Sufficient color contrast (4.5:1 minimum)
- Focus indicators
- Skip to content link

## 10. Browser & Device Compatibility

### 10.1 Browsers
- Chrome (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- Edge (last 2 versions)

### 10.2 Devices
- iPhone (iOS 14+)
- Android devices (Android 10+)
- Tablets (iPad, Android tablets)
- Desktop (Windows, macOS)

## 11. Forms & Interactions

### 11.1 Contact Form Fields
- Name (required)
- Phone (required, validated)
- Service type / Description (optional)
- Submit button

### 11.2 Form Validation
- Client-side validation (JavaScript)
- Visual feedback (error states, success states)
- Clear error messages in Russian
- Phone number format validation

### 11.3 Form Submission
- Simple mailto: link or
- FormSubmit.co / Formspree.io integration or
- Custom backend (if available)

## 12. Analytics & Tracking

- Google Analytics 4 setup
- Event tracking for:
  - Phone clicks
  - Form submissions
  - CTA button clicks
  - Scroll depth
- Facebook Pixel (optional)
- Yandex.Metrika (recommended for Belarus market)

## 13. Legal Requirements

- Privacy policy link
- Cookie consent (if using cookies)
- Business registration info (IP, UNP)
- Contact information

## 14. Content Guidelines

### 14.1 Tone of Voice
- Professional but approachable
- Clear and concise
- Action-oriented
- Trustworthy
- Russian language (native quality)

### 14.2 Content Principles
- Benefit-focused (not feature-focused)
- Address customer pain points
- Build trust and credibility
- Create urgency
- Clear calls to action

## 15. Future Scalability

- Clean, modular code
- CSS variables for easy theming
- Commented code sections
- Easy to add new sections
- Prepared for multi-language (structure)
- Easy integration with CMS if needed

## 16. Testing Requirements

### 16.1 Functionality Testing
- All links working
- Forms submitting correctly
- Phone links working on mobile
- Responsive behavior on all breakpoints

### 16.2 Performance Testing
- Google PageSpeed Insights
- GTmetrix
- WebPageTest.org
- Core Web Vitals check

### 16.3 Cross-Browser Testing
- Test on all major browsers
- Test on real mobile devices
- Check for visual bugs

### 16.4 SEO Testing
- Schema markup validator
- Mobile-friendly test (Google)
- Check meta tags
- Test local SEO elements

## 17. Deliverables

1. Single HTML file with inline CSS and JavaScript
2. Optimized images (separate folder)
3. README.md with setup instructions
4. This technical specification document
5. Project implementation plan

## 18. Success Metrics

- Page load time < 2.5s
- Mobile-friendly score: 100/100
- PageSpeed score: 90+
- Bounce rate: < 50%
- Conversion rate target: 5-10%
- Average session duration: 2+ minutes

## 19. Maintenance & Updates

- Easy content updates (clearly commented sections)
- Simple image replacement
- Phone number/contact info easy to update
- Pricing updates straightforward
- No complex dependencies

## 20. Launch Checklist

- [ ] All content proofread (Russian)
- [ ] All images optimized
- [ ] All links tested
- [ ] Forms working
- [ ] Mobile responsive
- [ ] SEO elements implemented
- [ ] Analytics installed
- [ ] Performance optimized
- [ ] Cross-browser tested
- [ ] Legal info included
- [ ] DNS configured
- [ ] SSL certificate installed

---

**Document Version:** 1.0  
**Last Updated:** October 23, 2025  
**Prepared for:** Replit Project Implementation