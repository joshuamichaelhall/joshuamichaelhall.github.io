---
layout: page
title: Certifications
permalink: /certifications/
---

# Certifications

<div class="cert-hero">
  <div class="cert-stats-row">
    <div class="stat-item">
      <span class="stat-number">CCP</span>
      <span class="stat-label">CMMC Certified Professional</span>
    </div>
    <div class="stat-item">
      <span class="stat-number">Sec+</span>
      <span class="stat-label">DoD 8140 IAT II</span>
    </div>
    <div class="stat-item">
      <span class="stat-number">AWS SAA</span>
      <span class="stat-label">Solutions Architect</span>
    </div>
    <div class="stat-item">
      <span class="stat-number">Tier 3</span>
      <span class="stat-label">Favorably Adjudicated</span>
    </div>
  </div>
</div>

<div class="active-certs">
  <div class="cert-item current">
    <h3>CMMC Certified Professional (CCP)</h3>
    <p>CMMC assessment methodology and NIST 800-171 controls. Eligible to serve on C3PAO assessment teams. Verifiable on the Cyber AB Marketplace.</p>
    <span class="cert-meta">Active</span>
  </div>

  <div class="cert-item current">
    <h3>CompTIA Security+ CE</h3>
    <p>Meets the DoD 8140 IAT Level II baseline.</p>
    <span class="cert-meta">Active (November 2025)</span>
  </div>

  <div class="cert-item current">
    <h3>AWS Certified Solutions Architect - Associate</h3>
    <p>AWS architecture, services, and security practices.</p>
    <span class="cert-meta">Active (November 2025)</span>
  </div>

  <div class="cert-item current">
    <h3>CompTIA A+</h3>
    <p>Hardware, operating systems, networking, and troubleshooting.</p>
    <span class="cert-meta">Active</span>
  </div>

  <div class="cert-item current">
    <h3>CompTIA Project+ | Google Project Management Certificate</h3>
    <p>IT project lifecycle, resourcing, and stakeholder management.</p>
    <span class="cert-meta">Project+ lifetime (2020) | Google PM (2023)</span>
  </div>
</div>

<div class="verification-section">
  <p><strong>Background investigation:</strong> Tier 3 favorably adjudicated (required for CMMC CCP). U.S. Citizen, ready for Secret sponsorship.</p>
</div>

<style>
.cert-hero {
  background: var(--bg-content);
  border: 2px solid var(--primary-color);
  border-radius: 12px;
  padding: 2rem;
  margin-bottom: 3rem;
  text-align: center;
}

.cert-stats-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1rem;
  margin-top: 2rem;
}

.stat-item {
  padding: 1rem;
  background: rgba(3, 102, 214, 0.05);
  border-radius: 8px;
}

.stat-number {
  display: block;
  font-size: 2rem;
  font-weight: 700;
  color: var(--primary-color);
}

.stat-label {
  display: block;
  font-size: 0.9rem;
  color: var(--text-muted);
  margin-top: 0.25rem;
}






.active-certs {
  display: grid;
  gap: 1.5rem;
  margin: 2rem 0;
}

.cert-item {
  background: var(--bg-content);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 1.5rem;
}

.cert-item.current {
  border-color: var(--primary-color);
  box-shadow: 0 2px 8px rgba(3, 102, 214, 0.1);
}

.cert-item h3 {
  margin-top: 0;
  color: var(--primary-color);
}

.cert-meta {
  display: inline-block;
  font-size: 0.85rem;
  color: var(--text-muted);
  background: rgba(0, 0, 0, 0.05);
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  margin-top: 0.5rem;
}




















.verification-section {
  background: var(--bg-content);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 2rem;
  margin: 2rem 0;
}




@media (max-width: 768px) {
  .cert-stats-row {
    grid-template-columns: repeat(2, 1fr);
  }
  
}
</style>