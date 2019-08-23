https://github.com/RexSuper/RichEditor
*前提：

a.所有本地资源转成在线资源 三端共通

b.一切原理源于
`<div id="editor" contenteditable="true"></div> RE.editor = document.getElementById('editor')
以下用RE.editor代指
`
### 1.插入视频后不能编辑？
解决方案：`&nbsp;<video controls="controls" poster="' +posterUrl+ '" src="' + url + '" ' + custom +'></video>&nbsp;<br></br>`
前后用包裹“&nbsp;”

### 2.插入视频后如何默认显示第一帧？
解决方案：web端由于可以autoplay所以可以采用  initial-time="0.01",但是客户端不行Android：

localfile->bitmap -> byte[] -> url -> <video poster=url ..../>
```
public Bitmap getVideoThumbnail(String filePath) {
        Bitmap b = null;
        MediaMetadataRetriever retriever = new MediaMetadataRetriever();
        try {
            retriever.setDataSource(filePath);
            b = retriever.getFrameAtTime();
        } catch (IllegalArgumentException e) {
            e.printStackTrace();
        } catch (RuntimeException e) {
            e.printStackTrace();

        } finally {
            try {
                retriever.release();
            } catch (RuntimeException e) {
                e.printStackTrace();
            }
        }
        return b;
}
```

### 3.font-size !=font size 如何指定字体大小?contenteditable下暂未解决

### 4.如何在插入后,让光标在屏幕范围内？

a.直接滚到底部`RE.editor.scrollIntoView(false)`
b.滚到光标所在位置`window.getSelection().anchorNode.scrollIntoView({behavior: "smooth"})`客户端无效 这就很难受
c.window.getSelection().anchorNode.scrollIntoView(false) 只有最后一行时候有效
有空就更新