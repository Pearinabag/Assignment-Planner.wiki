## 2. Project Structure

The project contains the following files:

<table>
<thead>
<tr>
<th>File</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>index.html</code></td>
<td>Main website structure and interface</td>
</tr>
<tr>
<td><code>style.css</code></td>
<td>Website styling and responsive design</td>
</tr>
<tr>
<td><code>planner.js</code></td>
<td>Main application functionality</td>
</tr>
<tr>
<td><code>icon.svg</code></td>
<td>Logo for Google Chrome and desktop computers</td>
</tr>
<tr>
<td><code>icon.png</code></td>
<td>Logo for iOS home-screen shortcuts</td>
</tr>
<tr>
<td><code>README.md</code></td>
<td>Project documentation</td>
</tr>
</tbody>
</table>

### Logo System

The project uses two different logo formats for different purposes.

**SVG — `icon.svg`**
- Used as the browser favicon.
- Designed for Google Chrome and computers.
- Scales without losing image quality.

**PNG — `icon.png`**
- Used for the iOS home-screen icon.
- Referenced through the `apple-touch-icon` HTML property.
- Recommended dimensions: 180 × 180 pixels.

### HTML Logo References

The HTML should contain:

```html
<link rel="icon" href="icon.svg" type="image/svg+xml">
<link rel="icon" href="icon.png" type="image/png">
<link rel="apple-touch-icon" href="icon.png">
```

**Important:** Both files must remain in the repository root alongside `index.html`.

Do not remove either icon. They serve different purposes.