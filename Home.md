## Documentation

1. Require Class

	`require_once 'vkCoverClass.php';`
2. Create VK object
	
	`$vk = new CoverVK ({GROUP_ID}, {TOKEN});`
3. Get a link for downloading the cover

	`$url = $vk->getCoverUrl({CROP_X}, {CROP_Y}, {CROP_X2}, {CROP_Y2});`
4. Download the cover to the VK server
	
	`$load = $vk->uploadPhoto($url, {PHOTO});`
5. Set the cover to your group

	`$vk->installCover($load['hash'], $load['photo']);`
## Variables

	{GROUP_ID} - Group Numeric Id

	{TOKEN} - User Token with rights photos

	{CROP_X} - The X coordinate of the upper-left corner for cropping an image.

	{CROP_Y} - The Y coordinate of the upper-left corner for cropping an image.

	{CROP_X2} - The X coordinate of the lower right corner for cropping an image.

	{CROP_Y2} - The Y coordinate of the lower right corner for cropping an image.

	{PHOTO} - Name of the cover file