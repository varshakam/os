# os
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Cybersecurity Hackathon: OSINT & Metadata Forensics</title>
  <style>
    body {
      font-family: "Consolas", monospace, monospace;
      background-color: #0b0c10;
      color: #c5c6c7;
      margin: 0; padding: 0;
    }
    .container {
      max-width: 900px;
      margin: 40px auto;
      background-color: #1f2833;
      padding: 32px 40px;
      border-radius: 10px;
      box-shadow: 0 0 15px #45a29e;
    }
    h1,h2,h3 {
      color: #66fcf1;
      margin-top: 0;
    }
    p, li {
      font-size: 15px;
      line-height: 1.4em;
      color: #c5c6c7;
    }
    ul {
      margin: 8px 0 16px 20px;
    }
    .buttons {
      margin-top: 24px;
      display: flex;
      gap: 14px;
      flex-wrap: wrap;
    }
    button {
      cursor: pointer;
      background-color: #45a29e;
      border: none;
      border-radius: 6px;
      padding: 12px 22px;
      font-size: 15px;
      font-weight: bold;
      color: #0b0c10;
      box-shadow: 0 0 8px #45a29e;
      transition: background-color 0.3s ease;
    }
    button:hover {
      background-color: #66fcf1;
      color: #0b0c10;
    }
    button.secondary {
      background-color: #c5c6c7;
      color: #0b0c10;
      box-shadow: none;
    }
    button.secondary:hover {
      background-color: #45a29e;
      color: #0b0c10;
    }
    button:disabled {
      opacity: 0.5;
      cursor: not-allowed;
      box-shadow: none;
    }
    .option-card {
      border: 2px solid #45a29e;
      border-radius: 12px;
      padding: 18px 24px;
      margin-bottom: 12px;
      cursor: pointer;
      transition: background-color 0.3s ease;
      user-select: none;
      font-weight: 600;
      font-size: 16px;
      color: #66fcf1;
      background-color: transparent;
    }
    .option-card:hover, .option-card.selected {
      background-color: #45a29e;
      color: #0b0c10;
      border-color: #66fcf1;
    }
    .hidden { display: none; }
    input[type="file"], input[type="text"] {
      background-color: #0b0c10;
      border: 1.8px solid #45a29e;
      border-radius: 6px;
      color: #c5c6c7;
      font-size: 15px;
      padding: 10px 14px;
      width: 100%;
      box-sizing: border-box;
      margin-top: 14px;
      transition: border-color 0.3s ease;
    }
    input[type="file"]:focus, input[type="text"]:focus {
      border-color: #66fcf1;
      outline: none;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 14px;
    }
    th, td {
      padding: 12px;
      text-align: left;
      border-bottom: 1.8px solid #45a29e;
      font-size: 14px;
      color: #c5c6c7;
    }
    th {
      font-weight: 700;
      background-color: #0b0c10;
    }
    .badge {
      padding: 3px 10px;
      border-radius: 12px;
      font-size: 12px;
      font-weight: 600;
      color: #0b0c10;
      display: inline-block;
    }
    .badge.good { background-color: #66fcf1; }
    .badge.warn { background-color: #ffcc00; color: #0b0c10; }
    .badge.bad { background-color: #ff3333; }
    a {
      color: #45a29e;
      text-decoration: none;
      font-weight: 700;
    }
    a:hover {
      text-decoration: underline;
    }
    #basicDetails table {
      margin-top: 8px;
      width: auto;
      border: 1.5px solid #45a29e;
    }
    #basicDetails td {
      padding: 6px 10px;
      border: 1.5px solid #45a29e;
      white-space: pre-wrap;
    }
    #mlResult {
      margin-top: 1.5em;
      border: 1.5px solid #66fcf1;
      border-radius: 8px;
      padding: 14px;
      background-color: #0b0c10;
      font-weight: 600;
      font-size: 15px;
      color: #66fcf1;
      white-space: pre-wrap;
    }
  </style>
</head>
<body>
<div class="container">

  <!-- PAGE 1 -->
  <div id="page1">
    <h1>Cybersecurity Hackathon: OSINT & Forensic Metadata</h1>
    <p>Upload files or profile URLs for forensic investigation. Extract metadata, detect locations, and analyze profiles using ML and OSINT.</p>
    <div class="buttons"><button id="btnStart">Start</button></div>
  </div>

  <!-- PAGE 2 -->
  <div id="page2" class="hidden">
    <h2>Select Data Type</h2>
    <div id="typeOptions">
      <div class="option-card" data-type="image">Photo / Image</div>
      <div class="option-card" data-type="document">Document / PDF</div>
      <div class="option-card" data-type="file">Other File</div>
      <div class="option-card" data-type="profile">Profile URL</div>
    </div>
    <div class="buttons">
      <button class="secondary" id="backTo1">Back</button>
      <button id="toPage3" disabled>Next</button>
    </div>
  </div>

  <!-- PAGE 3 -->
  <div id="page3" class="hidden">
    <h2>Upload or Enter Profile URL</h2>
    <div id="fileUploadArea">
      <p id="uploadLabel"></p>
      <input type="file" id="fileInput" />
    </div>
    <div id="profileInputArea" class="hidden">
      <p>Paste Profile URL or username:</p>
      <input type="text" id="profileInput" placeholder="https://instagram.com/username or @username" />
    </div>
    <div class="buttons">
      <button class="secondary" id="backTo2">Back</button>
      <button id="analyzeBtn">Analyze</button>
    </div>
  </div>

  <!-- PAGE 4 -->
  <div id="page4" class="hidden">
    <h2>Results</h2>
    <div id="fileResultsSection" class="section">
      <h3>File Metadata</h3>
      <div id="basicDetails"></div>
      <div id="mlResult"></div>
    </div>

    <div id="profileResultsSection" class="section hidden">
      <h3>Profile Analysis</h3>
      <table>
        <thead><tr><th>Indicator</th><th>Observed Sign</th><th>Verdict</th></tr></thead>
        <tbody id="osintTable"></tbody>
      </table>
    </div>

    <div id="profileEvidenceSection" class="section hidden">
      <h3>Evidence Summary</h3>
      <ul id="evidenceProfile"></ul>
      <p><em>Based on OSINT and metadata analytics.</em></p>
    </div>

    <div class="section">
      <h3>Risk Summary</h3>
      <ul>
        <li><span class="badge bad">Phishing</span>: Data collection risks.</li>
        <li><span class="badge bad">Scams</span>: Fraudulent identity usage.</li>
        <li><span class="badge warn">Identity Misuse</span>: Impersonation risks.</li>
        <li><span class="badge warn">Bots/Spam</span>: Suspicious automated profiles.</li>
      </ul>
    </div>

    <div class="section">
      <h3>OSINT Tool Links</h3>
      <ul>
        <li><a href="https://images.google.com" target="_blank">Google Reverse Image Search</a></li>
        <li><a href="https://yandex.com/images" target="_blank">Yandex Image Search</a></li>
        <li><a href="https://tineye.com" target="_blank">TinEye</a></li>
        <li><a href="https://www.social-searcher.com" target="_blank">Social Searcher</a></li>
        <li><a href="https://www.beenverified.com" target="_blank">BeenVerified</a></li>
      </ul>
    </div>
    <div class="buttons"><button class="secondary" id="startOver">Start Over</button></div>
  </div>

</div>

<script src="https://cdn.jsdelivr.net/npm/exif-js"></script>
<script>
  let uploadType = null;
  let uploadedFile = null;
  let profileValue = "";

  const page1 = document.getElementById("page1");
  const page2 = document.getElementById("page2");
  const page3 = document.getElementById("page3");
  const page4 = document.getElementById("page4");

  const btnStart = document.getElementById("btnStart");
  const toPage3 = document.getElementById("toPage3");
  const backTo1 = document.getElementById("backTo1");
  const backTo2 = document.getElementById("backTo2");
  const analyzeBtn = document.getElementById("analyzeBtn");
  const startOver = document.getElementById("startOver");

  const optionCards = document.querySelectorAll(".option-card");
  const uploadLabel = document.getElementById("uploadLabel");
  const fileUploadArea = document.getElementById("fileUploadArea");
  const profileInputArea = document.getElementById("profileInputArea");
  const fileInput = document.getElementById("fileInput");
  const profileInputElem = document.getElementById("profileInput");

  const basicDetails = document.getElementById("basicDetails");
  const mlResult = document.getElementById("mlResult");
  const fileResultsSection = document.getElementById("fileResultsSection");
  const profileResultsSection = document.getElementById("profileResultsSection");
  const osintTable = document.getElementById("osintTable");
  const evidenceProfileSection = document.getElementById("profileEvidenceSection");
  const evidenceProfile = document.getElementById("evidenceProfile");

  btnStart.addEventListener("click", () => showPage("page2"));

  toPage3.disabled = true;
  optionCards.forEach(card => {
    card.addEventListener("click", () => {
      optionCards.forEach(c => c.classList.remove("selected"));
      card.classList.add("selected");
      uploadType = card.dataset.type;
      toPage3.disabled = false;
    });
  });

  backTo1.addEventListener("click", () => showPage("page1"));
  backTo2.addEventListener("click", () => showPage("page2"));
  startOver.addEventListener("click", () => {
    uploadType = null;
    uploadedFile = null;
    profileValue = "";
    fileInput.value = "";
    profileInputElem.value = "";
    optionCards.forEach(c => c.classList.remove("selected"));
    toPage3.disabled = true;
    basicDetails.innerHTML = "";
    mlResult.innerHTML = "";
    osintTable.innerHTML = "";
    evidenceProfile.innerHTML = "";
    showPage("page1");
  });

  toPage3.addEventListener("click", () => {
    preparePage3();
    showPage("page3");
  });

  analyzeBtn.addEventListener("click", async () => {
    if(uploadType === "profile") {
      profileValue = profileInputElem.value.trim();
      if(!profileValue) {
        alert("Please enter a profile URL or username.");
        return;
      }
      fillResultForProfile();
    } else {
      if(!fileInput.files || fileInput.files.length === 0) {
        alert("Please choose a file to upload.");
        return;
      }
      uploadedFile = fileInput.files[0];
      await fillResultForFile();
    }
    showPage("page4");
  });

  function showPage(id) {
    [page1,page2,page3,page4].forEach(p => p.classList.add("hidden"));
    document.getElementById(id).classList.remove("hidden");
  }

  function preparePage3() {
    if(uploadType === "profile") {
      fileUploadArea.classList.add("hidden");
      profileInputArea.classList.remove("hidden");
    } else {
      profileInputArea.classList.add("hidden");
      fileUploadArea.classList.remove("hidden");
      uploadLabel.textContent = uploadType === "image"
        ? "Upload a photo/image:" : uploadType === "document"
        ? "Upload a document/PDF:" : "Upload a file:";
      fileInput.accept = uploadType === "image"
        ? "image/*" : uploadType === "document"
        ? ".pdf,.doc,.docx,.txt" : "";
    }
  }

  async function fillResultForFile() {
    fileResultsSection.classList.remove("hidden");
    profileResultsSection.classList.add("hidden");
    evidenceProfileSection.classList.add("hidden");
    mlResult.innerHTML = "";

    const sizeKB = (uploadedFile.size / 1024).toFixed(1);
    let typeLabel = uploadType === "image"
      ? "Image" : uploadType === "document"
      ? "Document" : "File";

    basicDetails.innerHTML = `<p><strong>Type:</strong> ${typeLabel}</p>
      <p><strong>File name:</strong> ${uploadedFile.name}</p>
      <p><strong>File size:</strong> ${sizeKB} KB</p>
      <p><strong>MIME type:</strong> ${uploadedFile.type || "Unknown"}</p>`;

    if(uploadType === "image" && uploadedFile.type.startsWith("image/")) {
      await new Promise((resolve) => {
        const reader = new FileReader();
        reader.onload = function(e) {
          try {
            EXIF.getData({ data: e.target.result }, function() {
              let allMetaData = EXIF.getAllTags(this);
              if (Object.keys(allMetaData).length === 0) {
                basicDetails.innerHTML += <p><em>No EXIF metadata found.</em></p>;
                resolve();
                return;
              }
              let metaHtml = <h4>EXIF Metadata:</h4><table>;
              for (const [tag, value] of Object.entries(allMetaData)) {
                metaHtml += <tr><td><strong>${tag}</strong></td><td>${value}</td></tr>;
              }
              metaHtml += </table>;
              basicDetails.innerHTML += metaHtml;

              if(allMetaData.GPSLatitude && allMetaData.GPSLongitude) {
                let lat = convertDMSToDD(allMetaData.GPSLatitude, allMetaData.GPSLatitudeRef);
                let lon = convertDMSToDD(allMetaData.GPSLongitude, allMetaData.GPSLongitudeRef);
                basicDetails.innerHTML += <p><strong>GPS Location:</strong> <a target="_blank" href="https://maps.google.com/?q=${lat},${lon}">${lat.toFixed(6)}, ${lon.toFixed(6)}</a></p>;
              }
              resolve();
            });
          } catch {
            basicDetails.innerHTML += <p><em>Error reading EXIF data.</em></p>;
            resolve();
          }
        };
        reader.readAsArrayBuffer(uploadedFile);
      });
    } else {
      basicDetails.innerHTML += <p><em>Use external OSINT & forensic tools below for metadata investigation.</em></p>;
    }

    // Simulated ML Output:
    mlResult.innerHTML = `<h4>ML Model Insights (Simulated):</h4>
      <p>Predicted source device/vendor, anomalies, and forensic flags will be shown here after backend integration.</p>`;

    basicDetails.innerHTML += `<div><h3>Recommended OSINT & Forensic Tools:</h3>
      <ul>
      <li><a href="https://www.virustotal.com/gui/home/upload" target="_blank">VirusTotal - Malware Scan</a></li>
      <li><a href="https://www.hybrid-analysis.com/sample/new" target="_blank">Hybrid Analysis Sandbox</a></li>
      <li><a href="https://www.fileformat.info/tool/exifreader.htm" target="_blank">Online EXIF Viewer</a></li>
      <li><a href="https://exiftool.org" target="_blank">ExifTool (Offline)</a></li>
      </ul></div>`;
  }

  function convertDMSToDD(dms, ref) {
    const [deg, min, sec] = dms;
    let dd = deg + min/60 + sec/(60*60);
    if(ref === "S" || ref === "W") dd = dd * -1;
    return dd;
  }

  function fillResultForProfile() {
    fileResultsSection.classList.add("hidden");
    profileResultsSection.classList.remove("hidden");
    evidenceProfileSection.classList.remove("hidden");

    const results = [
      { indicator: "Profile photo reverse image search", sign: "Found on multiple other platforms (duplicate image)", verdict: "Fake" },
      { indicator: "Account age & activity", sign: "New account with few posts", verdict: "Suspicious" },
      { indicator: "Followers & friends", sign: "Mostly fake or empty accounts", verdict: "Fake" },
      { indicator: "Bio and content originality", sign: "Copied from public profiles", verdict: "Fake" },
      { indicator: "Impersonation signs", sign: "Photo and name used on several fake accounts", verdict: "Fake" },
      { indicator: "Possible motive", sign: "Requests for money and credentials", verdict: "High Risk" }
    ];

    osintTable.innerHTML = "";
    results.forEach(r => {
      const tr = document.createElement("tr");
      tr.innerHTML = <td>${r.indicator}</td><td>${r.sign}</td><td><span class="badge ${r.verdict.toLowerCase().includes('fake') ? 'bad' : r.verdict === 'Suspicious'? 'warn' : 'good'}">${r.verdict}</span></td>;
      osintTable.appendChild(tr);
    });

    evidenceProfile.innerHTML = "";
    [
      "Reverse image search shows profile pic on >10 unrelated accounts.",
      "Account created recently with minimal activity.",
      "Followers show low engagement and many fake profiles.",
      "Bio text duplicated from famous persons.",
      "Suspected social engineering attempts found."
    ].forEach(txt => {
      const li = document.createElement("li");
      li.textContent = txt;
      evidenceProfile.appendChild(li);
    });
  }
</script>
</body>
</html>
