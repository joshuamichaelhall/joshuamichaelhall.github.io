---
layout: page
title: Portfolio
permalink: /portfolio/
---

# Portfolio

<div class="content-section">
  <p class="section-intro-text">Selected work from systems administration, security operations, and cloud projects.</p>

  <div class="portfolio-timeline">
    <div class="timeline-section">

      <div class="project-card featured">
        <div class="project-header">
          <h2>Security Remediation for Small Business Clients</h2>
        </div>
        <div class="project-status-line">
          <div class="project-status">TimothyTek | 2020 - 2023</div>
        </div>
        <div class="project-content-section">
          <div class="project-description">
            <p><strong>Unsecured wireless network</strong> (SC-7 Boundary Protection)</p>
            <ul>
              <li><strong>Situation:</strong> The client's ISP threatened to cut service over repeated copyright notices. An outside party was using the open WiFi.</li>
              <li><strong>Action:</strong> Installed a WatchGuard firewall, created an isolated guest VLAN, and applied bandwidth controls.</li>
              <li><strong>Result:</strong> No further violations, and service was kept.</li>
            </ul>

            <p><strong>Shared remote access accounts</strong> (AC-2 Account Management, IA-5 Authenticator Management)</p>
            <ul>
              <li><strong>Situation:</strong> An attacker was actively controlling the owner's workstation. 30 employees shared two RDP accounts.</li>
              <li><strong>Action:</strong> Rebuilt the environment with individual accounts, MFA, and network segmentation.</li>
              <li><strong>Result:</strong> Unauthorized access ended, with no further incidents.</li>
            </ul>

            <p><strong>Unmanaged accounting firm network</strong> (SI-2 Flaw Remediation, CM-6 Configuration Settings)</p>
            <ul>
              <li><strong>Situation:</strong> The network had no firewall, no antivirus, no patching, and widespread malware.</li>
              <li><strong>Action:</strong> Deployed a firewall, RMM, automated patching, and SOC monitoring.</li>
              <li><strong>Result:</strong> A clean network with no further incidents.</li>
            </ul>

            <p class="technologies">
              <strong>Technologies:</strong> WatchGuard firewalls, Atera RMM, Huntress EDR, SOC monitoring, Microsoft 365, MFA, VLAN segmentation
            </p>
          </div>
        </div>
      </div>

      <div class="project-card">
        <div class="project-header">
          <h2>Federal Cloud Resume</h2>
        </div>
        <div class="project-status-line">
          <div class="project-status">Archived - <a href="https://github.com/joshuamichaelhall/federal-cloud-resume">source on GitHub</a></div>
        </div>
        <div class="project-content-section">
          <div class="project-description">
            <p>A serverless resume site on AWS, built as a learning project with NIST 800-53 control mapping. The live site has been shut down to save costs; the code and documentation are archived on GitHub.</p>
            <ul>
              <li>S3 + CloudFront + API Gateway + Lambda + DynamoDB, custom domain with ACM</li>
              <li>IAM least privilege, HTTPS enforcement, S3 Origin Access Control, encryption at rest</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="project-card">
        <div class="project-header">
          <h2>Vanderbilt Hospital Enterprise Deployment</h2>
        </div>
        <div class="project-status-line">
          <div class="project-status">Apex Systems | 2015</div>
        </div>
        <div class="project-content-section">
          <div class="project-description">
            <p>Led an 11-person technical team that deployed 5,000+ Windows systems across a HIPAA-regulated hospital. Coordinated with clinical and administrative staff, and delivered on schedule with no security incidents.</p>
          </div>
        </div>
      </div>

      <div class="project-card">
        <div class="project-header">
          <h2>Launch School Backend Engineering</h2>
        </div>
        <div class="project-status-line">
          <div class="project-status">Completed 2023 - 2025</div>
        </div>
        <div class="project-content-section">
          <div class="project-description">
            <p>Mastery-based backend coursework in Ruby, PostgreSQL, HTTP, and networking, with an 80%+ score required to advance. This is the foundation for my scripting and automation work.</p>
          </div>
        </div>
      </div>

    </div>
  </div>
</div>
