# Update a repository with changes from the upstream repository

Once you've forked a project (repository/repo) on Github, you have a complete and separate copy.  This is wonderful because you can make all the changes you want without worrying that other people are overwriting your work.

However, once you've forked, it is easy to "fall behind" the upstream repo.  That is, after you fork, the owner of the upstream repo can continue to make changes.  One day you might want to modify those changes, but they don't appear in your forked copy.  This page describes how to pull changes from the upstream repo down into your forked copy.

Note: This procedure works as of 1/10/15.  Github has changed their web interface many times in the past, and may continue to do so in the future.  If your web interface does not match the one shown here, please leave a comment so that these instructions can be updated.

In the following images, pink text indicates general notes while green text indicates actions/clicks that should be made.

## Before we start

Before you begin the process of updating your repo, make sure that you haven't made any changes that would make yours different then the upstream repo.  For example, in Step 2, below, the web text circled in pinks says
```This branch is 1 commit ahead, 278 commits behind kcmckell/master```
This is BAD!  I had to start this process over because of that ```1 commit ahead``` business.

## Step-by-Step Procedure

### Step 1: Log in to your Github account.

![Contributor profile page](https://www.evernote.com/shard/s58/sh/87186ef5-4a06-44c7-bd0a-a9d2462ba24b/03926952576b5dbd/res/716d0ac6-baf9-4344-a450-3bac7287360a/skitch.png?resizeSmall&width=832)

### Step 2: Navigate to the downstream repo you wish to update.

![Forked repo page](https://www.evernote.com/shard/s58/sh/725d7904-8651-47db-8bb3-ffd77074c084/4aeba1c6aef3da72/res/22a58b63-b85b-47df-8fc4-32bb009e5ea4/skitch.png?resizeSmall&width=832)

### Step 3: You want to create a pull request.

![Forked pull request page](https://www.evernote.com/shard/s58/sh/9b87d238-a43a-48af-a1ab-21596c867c2e/206b641e97cdd4fb/res/3a12a2f1-502c-4c3a-bb4c-c3aaf0cfec15/skitch.png?resizeSmall&width=832)

### Step 4: By default, the direction of the pull is the reverse of what we need here (so switch it).

![Swap pull request end points](https://www.evernote.com/shard/s58/sh/ff7d9b81-31aa-4e4a-87f0-6a779d4c877f/3cdb77fed73fafbe/res/701d7678-9ae8-44cc-9d56-028a6b7c033e/skitch.png?resizeSmall&width=832)

### Step 5: Once the "base fork" has been set to your downstream repo and the "head fork" to the upstream repo, create a pull request.

![Create pull request prompt](https://www.evernote.com/shard/s58/sh/9b8114dc-4768-481c-8313-6922ae086a84/20b1933ec291a0d6/res/883bd8fc-222d-498f-b240-dc98e1e563d3/skitch.png?resizeSmall&width=832)

### Step 6: Name your update something snazzy.

![Create pull request title page](https://www.evernote.com/shard/s58/sh/832d623a-b1ea-4471-8f11-652fb0fae4d7/936c7a3a03615ea5/res/fb8910b3-cba3-4e0a-bc53-18954661102d/skitch.png?resizeSmall&width=832)

### Step 7: If everything went according to plan, you should be able to merge this pull request right away.

![Merge pull request](https://www.evernote.com/shard/s58/sh/1ca6b103-6539-4ec7-9bc8-4b721d335d78/340674fab1ecb05c/res/2dca2f55-5177-4af7-9cd0-381a29a6f745/skitch.png?resizeSmall&width=832)

## Conclusion

This procedure should pull any changes that are upstream of your forked repo and leave you with a "fresh" version of the upstream project.