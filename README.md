# Sodi
,منابع خلاقانه آموزشی 
async function analyzeLine(lineText){
  const skills = await fetch('/path/to/skills.json').then(r=>r.json()); // یا ارسال مستقیم
  const resp = await fetch('https://YOUR-SERVER/api/analyze', {
    method:'POST',
    headers:{'Content-Type':'application/json'},
    body: JSON.stringify({ line: lineText, skills })
  });
  const data = await resp.json();
  if(data.ok){
    // data.analysis را به UI تبدیل کنید
    showAnalysisInUI(data.analysis);
  } else {
    alert("خطا در تحلیل: " + (data.error||''));
  }
}
