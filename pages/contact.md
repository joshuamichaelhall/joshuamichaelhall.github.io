---
layout: page
title: Contact
permalink: /contact/
---

# Contact

<div class="contact-hero">
  <div class="contact-image">
    <img src="/assets/images/headshot.jpg" alt="Joshua Michael Hall" loading="lazy">
  </div>
</div>

<div class="content-section with-divider">
  <div class="availability-status">
    <span class="status-indicator available"></span>
    <p><strong>Status:</strong> Available immediately | Huntsville, AL | Tier 3 favorably adjudicated</p>
  </div>

  <p>Seeking Systems Administrator, IT Specialist, Compliance Analyst, or CMMC assessment team roles. CMMC Certified Professional (CCP), Security+ (DoD 8140 IAT II), AWS SAA.</p>

  <ul class="contact-info">
    <li><strong>Email</strong>: <a href="mailto:contact@joshuamichaelhall.com">contact@joshuamichaelhall.com</a></li>
    <li><strong>Phone</strong>: <a href="tel:3142697477">(314) 269-7477</a></li>
    <li><strong>GitHub</strong>: <a href="https://github.com/JoshuaMichaelHall">JoshuaMichaelHall</a></li>
  </ul>
</div>

<div class="content-section no-divider">
  <h2>Send a Message</h2>

  <div class="contact-form-container" id="contact-form">
    <form action="https://formspree.io/f/mvgaqjak" method="POST" class="contact-form" id="contactForm">
      <div class="form-group">
        <label for="name">Name</label>
        <input type="text" name="name" id="name" placeholder="Your name" required>
      </div>

      <div class="form-group">
        <label for="email">Email</label>
        <input type="email" name="email" id="email" placeholder="your.email@example.com" required>
      </div>

      <!-- This is a honeypot field to prevent spam -->
      <input type="text" name="_gotcha" style="display:none">

      <!-- Redirect after submission -->
      <input type="hidden" name="_next" value="https://joshuamichaelhall.com/thanks/">

      <!-- Custom subject line format -->
      <input type="hidden" name="_subject" value="Website Contact Form Submission">

      <div class="form-group full-width">
        <label for="subject">Subject</label>
        <select name="subject" id="subject" required>
          <option value="" disabled selected>Select a topic...</option>
          <optgroup label="Employment Opportunities">
            <option value="Systems Administrator Role">Systems Administrator Role</option>
            <option value="CMMC / Compliance Role">CMMC / Compliance Role</option>
            <option value="Other IT Role">Other IT Role</option>
          </optgroup>
          <option value="Other">Other</option>
        </select>
      </div>

      <div class="form-group full-width">
        <label for="message">Message</label>
        <textarea name="message" id="message" rows="5" placeholder="Your message..." required></textarea>
      </div>

      <button type="submit" class="btn primary-btn cta-main-btn">Send Message</button>
    </form>
  </div>

  <div class="note">
    <p><strong>Note:</strong> Please allow 1-2 business days for a response to your inquiry.</p>
  </div>
</div>
