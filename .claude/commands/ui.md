---
description: Add professional UI styling
---

Apply production-ready styling to current web app.

Stack: Tailwind CSS via CDN

Add to <head>:
```html
<script src="https://cdn.tailwindcss.com"></script>
```

Design system:
- Layout: max-w-4xl mx-auto px-4 py-8
- Typography: text-gray-900, headings font-semibold
- Buttons: 
  - Primary: bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg
  - Secondary: bg-gray-200 hover:bg-gray-300 text-gray-800
  - Danger: bg-red-600 hover:bg-red-700 text-white
- Inputs: border border-gray-300 rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500
- Cards: bg-white rounded-lg shadow-sm p-6
- Spacing: consistent space-y-4 for lists

Responsive:
- Mobile-first approach
- Stack on mobile, grid on desktop where appropriate

Preserve all functionality. Show result in browser.
