# TYPO3 7.6  How to create a backend form with folder selection.

## Related extension in this repository

jku_folderselector

## TCA configuration for the backend form

This will open the element browser, let you select a folder, and store the **Combined Identifier** of the selected directory at your database table.

        'config' => [
                'type' => 'group',
                'internal_type' => 'folder',
                'multiple' => false,
                'size' => 1,
                'minitems' => 0,
                'maxitems' => 1,
                'hideMoveIcons' => true,
            ],

## Read the files of the directory

Let the Controller use the **Combined Identifier** to read the files of the given folder.

      if($identifier){
            $resourceFactory = \TYPO3\CMS\Core\Resource\ResourceFactory::getInstance();
            $folder = $resourceFactory->getFolderObjectFromCombinedIdentifier($identifier);
            $storage = $resourceFactory->getStorageObjectFromCombinedIdentifier($identifier);
            $files = $storage->getFilesInFolder($folder);
            return $files;
        }
