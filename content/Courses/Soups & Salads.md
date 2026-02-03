```dataviewjs
// CONFIGURATION: Change this tag to search for different categories
const tagToSearch = "soupsandsalads";

// Define the folder to search in
const folderPath = "Recipes";

// Get all pages from the Recipes folder that have the matching tag
const pages = dv.pages(`"${folderPath}"`)
    .where(p => {
        // Check if page has the tag in any format
        const hasTag = p.file.tags.some(tag => 
            tag.toLowerCase() === `#${tagToSearch}` || 
            tag.toLowerCase() === tagToSearch
        );
        return hasTag;
    })
    .sort(p => p.file.name, 'asc');

// Display results
if (pages.length === 0) {
    dv.paragraph(`No recipes found with tag #${tagToSearch}`);
} else {
    for (let page of pages) {
        // Display recipe name as H4 header
        dv.header(4, page.file.link);
        
        // Read the note content
        const content = await dv.io.load(page.file.path);
        
        // Extract all image links ![[image.png]] or ![[image.png|width]]
        const wikiImageRegex = /!\[\[([^\]|]+(?:\.(png|jpg|jpeg|gif|webp|svg)))(?:\|[^\]]+)?\]\]/gi;
        
        const images = [];
        
        // Find wiki-style images
        let match;
        while ((match = wikiImageRegex.exec(content)) !== null) {
            images.push(match[1]);
        }
        
        // Display images with 300px width
        if (images.length > 0) {
            for (let img of images) {
                dv.paragraph(`![[${img}|300]]`);
            }
        }
    }
}
```

