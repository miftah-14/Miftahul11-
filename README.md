
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>JUDUL_FILM</title>
  <style>
    :root{--bg:#0b0b0b;--card:#111;--accent:#00e0a3;--muted:#cfcfcf}
    *{box-sizing:border-box}
    body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial;color:var(--muted);background:var(--bg);display:flex;align-items:center;justify-content:center;min-height:100vh;padding:20px}
    .wrap{max-width:980px;width:100%;background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);border-radius:12px;padding:18px;box-shadow:0 8px 30px rgba(0,0,0,0.6)}
    header{display:flex;gap:12px;align-items:center}
    .thumb{width:160px;height:90px;background:#222;border-radius:8px;flex:0 0 160px;object-fit:cover}
    h1{margin:0;font-size:1.25rem;color:var(--accent)}
    p{margin:6px 0 0 0;color:#bdbdbd;font-size:0.95rem}
    .player{margin-top:14px;border-radius:8px;overflow:hidden;background:#000}
    video{width:100%;height:auto;display:block;background:#000}
    .note{margin-top:10px;font-size:0.9rem;color:#9a9a9a}
    .actions{margin-top:12px;display:flex;gap:8px;flex-wrap:wrap}
    .btn{padding:8px 12px;border-radius:8px;background:transparent;border:1px solid #222;color:var(--muted);cursor:pointer}
    .small{font-size:0.85rem;color:#8f8f8f}
    @media (max-width:600px){.thumb{display:none}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <!-- Ganti src di bawah dengan URL thumbnail kamu -->
      <img class="thumb" src="YOUR_THUMBNAIL_URL" alt="Thumbnail">
      <div>
        <h1>JUDUL_FILM</h1>
        <p class="small">Sumber: Google Drive — pastikan file di-share "Anyone with the link".</p>
      </div>
    </header>

    <div class="player" id="player">
      <!-- Opsi A: HTML5 <video> menggunakan direct-download dari Drive (tidak selalu berfungsi karena CORS) -->
      <video id="html5player" controls poster="YOUR_THUMBNAIL_URL" crossorigin="anonymous">
        <source src="https://drive.google.com/uc?export=download&id=YOUR_FILE_ID" type="video/mp4">
        Browser tidak mendukung tag video.
      </video>

      <!-- Opsi B (fallback): iframe preview Drive (lebih andal untuk preview di web) -->
      <iframe id="driveIframe" style="width:100%;height:56.25vh;border:0;display:none" 
              src="https://drive.google.com/file/d/YOUR_FILE_ID/preview" allow="autoplay; encrypted-media; fullscreen">
      </iframe>
    </div>

    <div class="actions">
      <button class="btn" onclick="tryVideo()">Gunakan HTML5 Player</button>
      <button class="btn" onclick="useIframe()">Gunakan Drive Preview (iframe)</button>
      <button class="btn" onclick="copyLink()">Salin Link Share</button>
    </div>

    <p class="note">Tips: Jika video tidak mau dimainkan di `<video>`, klik tombol "Gunakan Drive Preview (iframe)".</p>
  </div>

  <script>
    const fileId = 'https://drive.google.com/file/d/1AxC9O83cs-1ByMuTexSGEMZ3-SzZirdj/view?usp=drivesdk'; // GANTI DI SINI juga
    const shareLink = `https://drive.google.com/file/d/${fileId}/view?usp=sharing`;
    const directDownload = `https://drive.google.com/uc?export=download&id=${fileId}`;
    const iframe = document.getElementById('driveIframe');
    const vid = document.getElementById('html5player');

    function tryVideo(){
      // set src ke direct download (jika belum)
      if(!vid.querySelector('source').src.includes(fileId)){
        vid.querySelector('source').src = directDownload;
        vid.load();
      }
      vid.style.display = 'block';
      iframe.style.display = 'none';
    }

    function useIframe(){
      if(!iframe.src.includes(fileId)){
        iframe.src = `https://drive.google.com/file/d/${fileId}/preview`;
      }
      iframe.style.display = 'block';
      vid.style.display = 'none';
    }

    function copyLink(){
      navigator.clipboard?.writeText(shareLink).then(()=>alert('Link share disalin ke clipboard:\n'+shareLink), ()=>alert('Tidak bisa menyalin. Salin manual:\n'+shareLink));
    }

    // Coba set default: kalau video gagal autoplay, tampilkan tombol untuk iframe
    // (tidak perlu diubah)
  </script>
</body>
</html>
