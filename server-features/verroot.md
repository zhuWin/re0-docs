# verroot - 版本更新服 HTTP 根目录
> TODO: 文件承载尚未实现，此外需要支持 re0server.toml，
> 缺省 Data URL 也需要改成 http://<host>:<port>/fenshuajiang/data 而非当前 http://<host>:<port>/data
期望是该目录作为版本服的 HTTP 根目录，优先从这里读文件，如果不存在则根据配置自动生成或 404

同时 `gamedataDir` 链接到根目录下 /fenshuajiang/data 目录，使得客户端可以获取远程资源
例如, GET /re0server.toml 下 `gamedataDir` -> `<re0 运行目录>/data`

## 用户上传头像

客户端 g_App:GetImgCDN() -> 版本服 version.inf [Data] URL 键，例如 http://res.fsj.mqgamer.com/fenshuajiang/data/

```lua
function CPhotoItem:DownloadPicture( nAccountID, nIndex )
	if not nAccountID then return end;
	self.m_nPictureIndex = nIndex;
	self.m_nAccountID = nAccountID;
	if self.m_nAccountID == g_App:GetAccountID() then
		self.m_pBtnDelete:ShowWnd( true );
	else
		self.m_pBtnDelete:ShowWnd( false );
	end

	local szPictureLoadPath = g_App:GetImgCDN() .. "uploads/user_image/" .. g_App:GetServerID() .. "/";
	local szPhotoLoadPath = szPictureLoadPath .. "public/" .. nAccountID .. "/Photo_" .. nIndex .. ".jpg";	--先下载已审核图片   
	GetGammaFileMgr():Load( szPhotoLoadPath, true, false, self.m_PublicPhotoLoadListener );
end

function CPhotoItem:OnPublicPhotoLoadedEnd( this, szFileName, pBuffer, nSize )
	if nSize == 0 then
		--若已审核图片不存在，先隐藏该列 
		self:GetParent():SetSubItemVisible( false, 0, self.m_nPictureIndex );
		self:GetParent():SetColumnWidth( self.m_nPictureIndex, 0 );
		if g_App:GetAccountID() == self.m_nAccountID then 
			local szPictureLoadPath = g_App:GetImgCDN() .. "uploads/user_image/" .. g_App:GetServerID() .. "/";
			local szPhotoNotCheckPath = szPictureLoadPath .. "private/" .. g_App:GetPictureKey() .. "/Photo_" .. self.m_nPictureIndex .. ".jpg";
			GetGammaFileMgr():Load( szPhotoNotCheckPath, true, false, self.m_PrivatePhotoLoadListener );
		end
		return;
	end
	self:DecodePictureDataAndShowWnd( pBuffer, nSize );
end
```

g_App:GetServerID()

/data/uploads/user_image/1/public/2606584570/Photo_0.jpg
/data/uploads/user_image/1/public/2606584570/Photo_3.jpg
/data/uploads/user_image/1/public/2606584570/Photo_2.jpg
/data/uploads/user_image/1/public/2606584570/Photo_1.jpg
/data/uploads/user_image/1/public/2606584570/Photo_4.jpg
/data/uploads/user_image/1/private//Photo_0.jpg
/data/uploads/user_image/1/private//Photo_1.jpg
/data/uploads/user_image/1/private//Photo_2.jpg
/data/uploads/user_image/1/private//Photo_3.jpg
/data/uploads/user_image/1/private//Photo_4.jpg