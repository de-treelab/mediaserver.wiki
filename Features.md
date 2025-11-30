# Features

This document compiles a (possibly incomplete) list of features of this Mediaserver. See [Planned Features](./Planned-Features.md) to see a list of features planned for the future. 

## File Uploads

Freely upload files of various sizes to your mediaserver. The Mediaserver is not limited by any file type. It will gladly accept any file you present it. Built in support exists for Image files, Video files, Audio files and PDFs. 

## Plugins

You can extend the functionality of your Mediaserver by installing plugins that customize the behaviour for different files. See [Customization](./Customization.md#plugins) for details. 

## Tagging

You can freely tag your files any way you want to. Either provide tags when uploading files or edit them on a file by file basis. You can query your documents using the tags you assigned to them. The tag queries support the following syntax:

```sh
# Search for multiple tags:
application/pdf & quality:good & vacation/2025
```

```sh
# Search for one or the other tag:
application/pdf | image
```

```sh
# Exclude one tag:
!quality:bad
```

```sh
# Use grouping to create complex queries:
(application/pdf | image) & !quality:bad
```

There exist two different kinds of tags: Normal tags, that describe a document in a specific way. I.e. sunset, moon, etc. Additionally, you can provide meta-tags. These are of the form `key:value` (meta tags are indicated by the `:`). You can use these categorize your documents hierarchically. For example, you can use meta tags `quality:good`, `quality:medium` and `quality:bad` to rate the quality of images. If you want to rate all the images of your last vacation, you can query for `vacation/2025 & !quality` to show you all documents that are part of the `vacation/2025` document set that do not have a quality tag yet. You could also use the meta tags `family:member1`, `family:member2`, ... to describe documents relating to your family and use the query `vacation/2025 & family` to query all vacation documents with your family. 
The advantage of meta tags is, that you can also query for the key only and include all values. Think about when to use normal tags and when to use meta tags. 

The mediaserver only applies very simple automatic tagging regarding the type of file uploaded and the upload date. Other tags need to be assigned by users of the mediaserver. 
