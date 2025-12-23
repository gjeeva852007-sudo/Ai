# Ai
..
<div id="perplexity-clone" style="max-width: 800px; margin: 0 auto; padding: 20px; font-family: Arial, sans-serif;">
  <h1 style="color: #1a73e8;">AI Search</h1>
  <input type="text" id="queryInput" placeholder="Ask anything..." style="width: 100%; padding: 12px; border: 1px solid #ddd; border-radius: 8px; font-size: 16px;">
  <button onclick="searchAI()" style="margin-top: 10px; padding: 12px 24px; background: #1a73e8; color: white; border: none; border-radius: 8px; cursor: pointer;">Search</button>
  <div id="response" style="margin-top: 20px; padding: 16px; background: #f9f9f9; border-radius: 8px; white-space: pre-wrap;"></div>
</div>

<script>
function searchAI() {
  const query = document.getElementById('queryInput').value;
  document.getElementById('response').innerHTML = `Searching for: "${query}"...

[AI Response with citations would load here via Bubble API call]`;
  // In Bubble: Use "Run JavaScript" action or plugin to call OpenAI/Groq API [web:30]
}
</script>
