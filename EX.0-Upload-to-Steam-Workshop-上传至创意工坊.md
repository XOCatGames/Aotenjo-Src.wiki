**NOTE: 此功能将在0.5.0.3版本更新后可用 / This section will apply after version 0.5.0.3**

**NOTE: 此功能将在0.5.0.3版本更新后可用 / This section will apply after version 0.5.0.3**

**NOTE: 此功能将在0.5.0.3版本更新后可用 / This section will apply after version 0.5.0.3**
### 上传到 Steam 创意工坊  
在上传模组之前，请确保你已经**签署了 [Steam 创意工坊法律协议](https://steamcommunity.com/workshop/workshoplegalagreement/)**。签署后，你就可以使用游戏内**上传至创意工坊**按钮来提交你的模组。  
<img width="994" height="568" alt="image" src="https://github.com/user-attachments/assets/c2dcc10a-d922-4401-928c-9151da2c9cd6" />

请在 `modinfo.json` 文件中编辑模组的标题和描述。并在同一目录下放置一个**PNG 格式**、尺寸不超过 **512×512** 的预览图片，文件名必须是`img.png`。准备好后，点击 **上传至创意工坊** 按钮发布你的模组。  
```
├─ img.png
├─ modinfo.json
├─ script
└─ texture
```
上传完成后，浏览器会自动打开创意工坊页面，你可以在此查看或更新模组的详细信息。模组默认会以**隐藏模式**上传——需要你手动将其更改为公开。

上传后，模组会获得一个唯一的 **物品 ID（item ID）**，可以通过以下链接获取：  
`https://steamcommunity.com/sharedfiles/filedetails/?id=[item_id]`  

如果你想在之后更新模组，请在 `modinfo.json` 文件中添加以下一行：  
```json
"workshopId": "[item_id]"
```
然后再次上传。这样会更新现有的创意工坊项目，而不是创建一个新的模组。

<img width="688" height="163" alt="image" src="https://github.com/user-attachments/assets/78b517f5-4903-4da1-add0-bfbd0a1c2cdc" /> 

### Upload Your Mod to Steam Workshop  

Before uploading your mod, make sure you have **signed the [Steam Workshop Legal Agreement](https://steamcommunity.com/workshop/workshoplegalagreement/)** — this is required for all creators. Once signed, you can use the in-game **Upload to Workshop** button to submit your mod.  
<img width="1006" height="571" alt="image" src="https://github.com/user-attachments/assets/9f5d078d-e3f5-4f20-a051-8ac46677c95c" />

Edit your mod’s title and description in the `modinfo.json` file. Include a preview image in **PNG format**, no larger than **512×512**, named exactly **`img.png`**, and place it in the same directory as `modinfo.json`. Once everything is ready, click the **Upload to workshop** button to publish your mod.  
```
├─ img.png
├─ modinfo.json
├─ script
└─ texture
```
After submission, your browser will open the Workshop page where you can review or update your item details. Your mod will be uploaded with **Hidden visibility** by default — you’ll need to change it manually. 

Once uploaded, your mod will have a unique **item ID**, accessible via  
`https://steamcommunity.com/sharedfiles/filedetails/?id=[item_id]`.  

If you wish to update your mod later, add a line like  
```json
"workshopId": "[item_id]"
```
to your `modinfo.json` file and upload again. This will update the existing Workshop item instead of creating a new one.
<img width="688" height="163" alt="image" src="https://github.com/user-attachments/assets/78b517f5-4903-4da1-add0-bfbd0a1c2cdc" />
