<script>
    function upload() {
        const text = document.getElementById('text').value;
        const fileInput = document.getElementById('file');
        const output = document.getElementById('output');
        
        if (text) {
            const p = document.createElement('p');
            p.textContent = text;
            output.appendChild(p);
        }
        
        if (fileInput.files.length > 0) {
            const file = fileInput.files[0];
            const url = URL.createObjectURL(file);
            let media;
            
            if (file.type.startsWith('image')) {
                media = document.createElement('img');
                media.style.maxWidth = '100%';
            } else if (file.type.startsWith('video')) {
                media = document.createElement('video');
                media.controls = true;
                media.style.maxWidth = '100%';
            }
            
            if (media) {
                media.src = url;
                output.appendChild(media);
            }
        }
    }
</script>
