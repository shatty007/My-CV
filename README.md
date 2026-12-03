# My-CV
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="CV of Satyendra Kumar, meteorology and geospatial analytics specialist with expertise in forest-fire monitoring and remote sensing.">
  <meta name="theme-color" content="#123c35">
  <title>Satyendra Kumar | CV</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #172a27;
      --muted: #52635f;
      --green: #123c35;
      --green-light: #e8f1ed;
      --gold: #c28b42;
      --paper: #fff;
      --canvas: #f3f6f4;
      --line: #dce5e0;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { margin: 0; color: var(--ink); background: var(--canvas); font: 16px/1.65 system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; }
    a { color: #176453; }
    .topbar { position: sticky; top: 0; z-index: 5; background: rgba(18, 60, 53, .97); color: white; box-shadow: 0 2px 12px #102d2730; }
    .nav { max-width: 1120px; min-height: 64px; margin: auto; padding: 10px 24px; display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    .brand { color: white; font-weight: 750; text-decoration: none; letter-spacing: .02em; }
    .nav-links { display: flex; align-items: center; gap: 22px; }
    .nav-links a { color: #e4efeb; text-decoration: none; font-size: .92rem; }
    .nav-links a:hover { color: white; text-decoration: underline; }
    .button { display: inline-flex; align-items: center; justify-content: center; gap: 8px; padding: 10px 16px; border: 1px solid transparent; border-radius: 7px; color: white; background: var(--green); text-decoration: none; font-weight: 700; }
    .button:hover { background: #0c302a; }
    .button-light { color: var(--green); background: white; }
    .button-light:hover { background: #eef4f1; }
    .hero { color: white; background: radial-gradient(ellipse at 85% 20%, #47745b 0, transparent 38%), linear-gradient(120deg, #123c35, #1d5143); }
    .hero-inner { max-width: 1120px; margin: auto; padding: 76px 24px 70px; }
    .eyebrow { color: #e5c48e; text-transform: uppercase; letter-spacing: .16em; font-weight: 750; font-size: .78rem; }
    h1 { margin: 10px 0 8px; font-size: clamp(2.5rem, 6vw, 4.5rem); line-height: 1.08; letter-spacing: -.04em; }
    .role { max-width: 760px; margin: 0; color: #e1ece7; font-size: clamp(1.05rem, 2vw, 1.35rem); }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 26px; }
    .contact-strip { display: flex; flex-wrap: wrap; gap: 10px 24px; margin-top: 30px; color: #e1ece7; font-size: .95rem; }
    .contact-strip a { color: white; }
    main { max-width: 1120px; margin: 34px auto 70px; padding: 0 24px; }
    .layout { display: grid; grid-template-columns: minmax(0, 1fr) 300px; gap: 26px; align-items: start; }
    .card { padding: 28px; border: 1px solid var(--line); border-radius: 12px; background: var(--paper); box-shadow: 0 8px 26px #18352b0a; }
    .card + .card { margin-top: 20px; }
    h2 { margin: 0 0 18px; color: var(--green); font-size: 1.4rem; line-height: 1.3; }
    h3 { margin: 0; font-size: 1.08rem; }
    p { margin: 0 0 14px; }
    .summary { font-size: 1.04rem; color: #344742; }
    .skills { display: flex; flex-wrap: wrap; gap: 9px; }
    .skill { padding: 7px 11px; border: 1px solid #d5e5dd; border-radius: 999px; color: #244b3e; background: var(--green-light); font-size: .88rem; }
    .job { padding: 0 0 22px 18px; border-left: 2px solid #d5e5dd; position: relative; }
    .job:last-child { padding-bottom: 0; }
    .job::before { content: ""; position: absolute; top: 6px; left: -6px; width: 10px; height: 10px; border-radius: 50%; background: var(--gold); }
    .job-head { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 4px 16px; }
    .company { color: var(--green); font-weight: 700; }
    .date { color: var(--muted); font-size: .92rem; }
    .job-title { margin: 2px 0 10px; color: var(--muted); font-weight: 650; }
    ul { margin: 8px 0 0; padding-left: 21px; }
    li { margin: 5px 0; }
    .subheading { margin: 15px 0 3px; color: #315449; font-size: .96rem; font-weight: 750; }
    .sidebar { position: sticky; top: 86px; }
    .sidebar .card { padding: 22px; }
    .sidebar h2 { font-size: 1.14rem; }
    .sidebar p { color: var(--muted); font-size: .93rem; }
    .sidebar .button { width: 100%; }
    .contributions { list-style: none; padding: 0; }
    .contributions li { margin: 0; padding: 12px 0; border-top: 1px solid var(--line); }
    .pdf-section { margin-top: 26px; }
    .pdf-frame { display: block; width: 100%; height: min(1050px, 85vh); min-height: 600px; border: 1px solid var(--line); border-radius: 8px; background: #edf1ef; }
    .pdf-note { margin-top: 10px; color: var(--muted); font-size: .9rem; }
    footer { padding: 24px; text-align: center; color: var(--muted); border-top: 1px solid var(--line); background: white; font-size: .9rem; }
    @media (max-width: 800px) {
      .layout { grid-template-columns: 1fr; }
      .sidebar { position: static; grid-row: 1; }
      .nav-links { gap: 12px; }
      .nav-links a:not(.button) { display: none; }
    }
    @media (max-width: 520px) {
      .hero-inner { padding-top: 54px; }
      main { padding: 0 14px; }
      .nav { padding-inline: 14px; }
      .card { padding: 21px; }
      .pdf-frame { min-height: 480px; height: 72vh; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <nav class="nav" aria-label="Main navigation">
      <a class="brand" href="#home">SATYENDRA KUMAR</a>
      <div class="nav-links">
        <a href="#experience">Experience</a>
        <a href="#competencies">Expertise</a>
        <a href="#cv-pdf">PDF CV</a>
        <a class="button button-light" href="https://github.com/user-attachments/files/35821683/CV_2026.pdf" target="_blank" rel="noopener">View / Download CV</a>
      </div>
    </nav>
  </header>

  <section class="hero" id="home">
    <div class="hero-inner">
      <div class="eyebrow">Curriculum Vitae</div>
      <h1>Satyendra Kumar</h1>
      <p class="role">Meteorology Expert · Forest Fire Monitoring · Geospatial Analytics · Remote Sensing</p>
      <div class="hero-actions">
        <a class="button button-light" href="#experience">Explore experience</a>
        <a class="button" href="https://github.com/user-attachments/files/35821683/CV_2026.pdf" target="_blank" rel="noopener">Open CV PDF ↗</a>
      </div>
      <div class="contact-strip">
        <span>📍 Dehradun, Uttarakhand, India</span>
        <a href="mailto:sk7shatty7@gmail.com">✉ sk7shatty7@gmail.com</a>
        <a href="tel:+918791660218">☎ +91-8791660218</a>
        <a href="https://www.linkedin.com/in/satyendra-kumar-fsi/overlay/contact-info" target="_blank" rel="noopener">LinkedIn ↗</a>
      </div>
    </div>
  </section>

  <main>
    <div class="layout">
      <div class="content">
        <section class="card" aria-labelledby="profile-heading">
          <h2 id="profile-heading">Professional Profile</h2>
          <p class="summary">Dedicated GIS and Remote Sensing professional with 15+ years of experience in satellite-based forest fire management and disaster risk reduction. Recognized for contributions to forest fire monitoring and the Forest Fire Danger Rating System. Expert in satellite data analytics, digital image processing, and geospatial intelligence, delivering impactful solutions for national environmental initiatives.</p>
        </section>

        <section class="card" id="competencies" aria-labelledby="competencies-heading">
          <h2 id="competencies-heading">Core Competencies</h2>
          <div class="skills">
            <span class="skill">Remote Sensing &amp; GIS</span>
            <span class="skill">Forest Fire Monitoring &amp; Early Warning</span>
            <span class="skill">Fire Danger Rating &amp; Risk Zonation</span>
            <span class="skill">Satellite Data Analysis</span>
            <span class="skill">Digital Image Processing</span>
            <span class="skill">Disaster Risk Management</span>
            <span class="skill">Google Earth Engine</span>
            <span class="skill">Python Geospatial Analysis</span>
            <span class="skill">Project Planning &amp; Management</span>
            <span class="skill">Stakeholder Coordination</span>
            <span class="skill">Technical Reporting &amp; Training</span>
            <span class="skill">Team Leadership</span>
          </div>
        </section>

        <section class="card" id="experience" aria-labelledby="experience-heading">
          <h2 id="experience-heading">Professional Experience</h2>
          <article class="job">
            <div class="job-head"><h3>Forest Survey of India, Dehradun</h3><span class="date">June 2013 – Present</span></div>
            <div class="job-title">Senior Technical Associate</div>
            <div class="subheading">Forest Fire Monitoring &amp; Risk Assessment</div>
            <ul>
              <li>Conducted near-real-time forest fire monitoring using MODIS and SNPP-VIIRS sensor data.</li>
              <li>Developed and implemented the Forest Fire Danger Rating System (FFDRS) based on the Fire Weather Index.</li>
              <li>Issued pre-fire alerts and performed burnt-area assessments at national scale.</li>
              <li>Generated Forest Fire Risk Zone Maps and led national burnt-area assessments.</li>
              <li>Delivered national-level presentations and trained officials in Remote Sensing and GIS applications.</li>
            </ul>
            <div class="subheading">GIS Administration, Architecture &amp; Workflow Design</div>
            <ul>
              <li>Managed secure access, user roles, and compliance with government IT standards; monitored system performance and optimized workflows.</li>
              <li>Migrated legacy GIS systems to ArcGIS Pro and planned scalable solutions for satellite imagery, forest inventory data, and spatial analytics.</li>
              <li>Integrated ArcGIS, ArcGIS Pro, and Enterprise with remote-sensing databases and national forest repositories.</li>
              <li>Configured Portal for ArcGIS with federated servers to support nationwide forest fire applications.</li>
              <li>Automated deployment and updates using Python scripts, reducing manual effort by 40%; designed centralized GIS workflows integrating satellite imagery and survey data.</li>
            </ul>
            <div class="subheading">Project Leadership &amp; Stakeholder Coordination</div>
            <ul>
              <li>Led cross-functional teams of GIS analysts, IT staff, and forestry experts to deliver enterprise GIS solutions.</li>
              <li>Defined project scope, timelines, and deliverables; coordinated stakeholders across departments to align GIS workflows with FSI objectives.</li>
              <li>Applied agile methodologies for iterative deployment and continuous improvement.</li>
              <li>Managed risks and compliance with government data-security policies; prepared project documentation and reports for leadership and audits.</li>
              <li>Conducted training and workshops to build capacity among forestry teams.</li>
            </ul>
          </article>
          <article class="job">
            <div class="job-head"><h3>Forest Survey of India, Dehradun</h3><span class="date">June 2011 – June 2013</span></div>
            <div class="job-title">Technical Associate</div>
            <ul>
              <li>Used remote-sensing techniques to identify illegal mining activities in the Aravalli Hills.</li>
              <li>Conducted forest-cover mapping for the Nagaland Forest Department.</li>
              <li>Performed ground inventory and field verification, strengthening geospatial dataset reliability.</li>
              <li>Supported multidisciplinary teams using GIS and remote sensing for environmental monitoring and resource management.</li>
            </ul>
          </article>
          <article class="job">
            <div class="job-head"><h3>Navteq India Pvt. Ltd., NCR Delhi</h3><span class="date">July 2010 – June 2011</span></div>
            <div class="job-title">Geographical Analyst</div>
            <ul>
              <li>Processed multi-temporal satellite imagery for navigation mapping and spatial analysis.</li>
              <li>Applied GIS techniques for Point of Interest (POI) coding and geospatial database development.</li>
              <li>Created high-quality navigation datasets and collaborated with cross-functional teams to maintain data integrity.</li>
            </ul>
          </article>
        </section>

        <section class="card" aria-labelledby="contributions-heading">
          <h2 id="contributions-heading">Key National Contributions</h2>
          <ul class="contributions">
            <li>Co-developer of the Nationwide Forest Fire Alert Dissemination System</li>
            <li>Architect of the Indian FFDRS Methodology</li>
            <li>Contributor to the National Burnt Area Assessment Framework</li>
            <li>Recognized by the Hon’ble Cabinet Minister (MoEFCC) for excellence in forest fire monitoring</li>
          </ul>
        </section>
      </div>

      <aside class="sidebar" aria-label="Contact and CV download">
        <section class="card">
          <h2>Contact</h2>
          <p>191 Lakshyavihar, Kaulagarh<br>Dehradun, Uttarakhand – 248195</p>
          <p><a href="mailto:sk7shatty7@gmail.com">sk7shatty7@gmail.com</a><br><a href="tel:+918791660218">+91-8791660218</a><br><a href="tel:+917579007741">+91-7579007741</a></p>
          <p><a href="https://www.linkedin.com/in/satyendra-kumar-fsi/overlay/contact-info" target="_blank" rel="noopener">LinkedIn profile ↗</a></p>
          <a class="button" href="https://github.com/user-attachments/files/35821683/CV_2026.pdf" target="_blank" rel="noopener">View / Download PDF</a>
        </section>
      </aside>
    </div>

    <section class="card pdf-section" id="cv-pdf" aria-labelledby="pdf-heading">
      <h2 id="pdf-heading">CV Document</h2>
      <iframe class="pdf-frame" src="https://github.com/user-attachments/files/35821683/CV_2026.pdf" title="Satyendra Kumar CV PDF" loading="lazy">
        <p>Your browser cannot display the PDF inline. <a href="https://github.com/user-attachments/files/35821683/CV_2026.pdf">Open or download the CV PDF</a>.</p>
      </iframe>
      <p class="pdf-note">If the document does not appear in the viewer, use the View / Download PDF button above.</p>
    </section>
  </main>

  <footer>© <span id="year">2026</span> Satyendra Kumar · Curriculum Vitae</footer>
</body>
</html>


![alt text](image.png)

SATYENDRA KUMAR Meteorology Expert USDMA
<img width="578" height="96" alt="image" src="https://github.com/user-attachments/assets/3aa44716-cb94-42c6-9498-394b3630cdc9" />

Forest Fire Monitoring , Geospatial Analytics Specialist, Remote sensing Expert Phone No: 8791660218
📍 191 Lakshyavihar, Kaulagarh, Dehradun, Uttarakhand – 248195
📧 sk7shatty7@gmail.com I📞 +91-8791660218 / +91-7579007741.
🔗 LinkedIn: https://www.linkedin.com/in/satyendra-kumar-fsi/overlay/contact-info





Dedicated GIS and Remote Sensing based geospatial professional with 15+ years of experience in satellite based forest fire management and disaster risk reduction. Nationally recognized to Forest Fire Alert System
and Forest Fire Danger Rating System. Expert in satellite data analytics, digital image processing, and geospatial intelligence, delivering impactful solutions for national environmental initiatives.

CORE COMPETENCIES
•	Remote Sensing & GIS – Advanced expertise in spatial data analysis and geospatial applications.
•	Forest Fire Monitoring & Early Warning Systems – Development and deployment of nationwide alert systems.
•	Forest Fire Danger Rating & Risk Zonation Modeling – Applied Fire Weather Index for predictive risk mapping.
•	Digital Image Processing & Satellite Data Analysis – Skilled in multi-sensor data integration and interpretation.
•	Disaster Risk Management & Resource Mapping – Experience in national-level hazard assessment and mitigation planning.
•	Google Earth Engine & Python-based Geospatial Analysis – Automated workflows for large-scale environmental datasets.
•	Project Planning & Management – Defined scope, timelines, and deliverables for national forest monitoring initiatives.
•	Stakeholder Coordination & Resource Allocation – Aligned GIS workflows with organizational objectives across departments.
•	Technical Reporting, Training & Team Leadership – Delivered national-level presentations, workshops, and capacity-building programs.

PROFESSIONAL EXPERIENCE
1)	Forest Survey of India, Dehradun
SENIOR TECHNICAL ASSOCIATE | June 2013 – Present
Forest Fire Monitoring & Risk Assessment
•	Conducted near real-time forest fire monitoring using MODIS & SNPP-VIIRS sensor data.
•	Developed and implemented the Forest Fire Danger Rating System (FFDRS) based on Fire Weather Index.
•	Issued pre-fire alerts and performed burnt area assessments at national scale.
 
•	Generated Forest Fire Risk Zone Maps and led National Burnt Area Assessments.
•	Delivered national-level presentations and trained officials in RS & GIS applications.
GIS Administration
•	Managed secure access, user roles, and compliance with government IT standards.
•	Monitored system performance and optimized workflows for forest resource mapping and reporting.
•	Migrated legacy GIS systems to ArcGIS Pro, enabling advanced spatial analysis.
GIS Architecture & Workflow Design
•	Planned scalable GIS solutions for handling satellite imagery, forest inventory data, and spatial analytics.
•	Integrated ArcGIS/ArcGIS Pro/Enterprise with remote sensing databases and national forest repositories.
•	Configured Portal for ArcGIS with federated servers to support nationwide forest fire applications.
•	Automated deployment and updates using Python scripts, reducing manual effort by 40%.
•	Designed centralized GIS workflows integrating satellite imagery and survey data.
Project Leadership & Stakeholder Coordination
•	Led cross-functional teams of GIS analysts, IT staff, and forestry experts to deliver enterprise GIS solutions.
•	Defined project scope, timelines, and deliverables for national forest monitoring initiatives.
•	Coordinated stakeholders across departments to align GIS workflows with FSI objectives.
•	Applied agile methodologies for iterative deployment and continuous improvement.
•	Managed risks and compliance, ensuring adherence to government data security policies.
•	Prepared project documentation and reports for senior leadership and external audits.
•	Conducted training and workshops to build capacity among forestry teams.
TECHNICAL ASSOCIATE | June 2011 – June 2013
•	Utilized remote sensing techniques to identify illegal mining activities in the Aravalli Hills.
•	Conducted forest cover mapping projects for the Nagaland Forest Department, ensuring accurate resource assessment.
•	Performed ground inventory and field verification, strengthening the reliability of geospatial datasets.
•	Supported multi-disciplinary teams in applying GIS and remote sensing for environmental monitoring and resource management.
 
2.	Navteq India Pvt. Ltd., NCR Delhi GEOGRAPHICAL ANALYST | July 2010 – June 2011
•	Processed multi-temporal satellite imagery to support navigation mapping and spatial analysis.
•	Applied GIS techniques for Point of Interest (PoI) coding and geospatial database development.
•	Contributed to the creation of accurate, high-quality navigation datasets for enterprise-level mapping solutions.
•	Collaborated with cross-functional teams to ensure data integrity and consistency across geospatial projects.
KEY NATIONAL CONTRIBUTIONS
•	Co-developer of Nationwide Forest Fire Alert Dissemination System
•	Architect of Indian FFDRS Methodology
•	Contributor to National Burnt Area Assessment Framework
•	Recognized by Hon’ble Cabinet Minister (MoEFCC) for excellence in forest fire monitoring



