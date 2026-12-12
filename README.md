# emojirades-website

The [Emojirades](https://emojirades.io) website, built with [Hugo](https://gohugo.io).

## Development

Prerequisites:

- Hugo 0.170 or later
- [Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass) (required since Hugo 0.170)

Clone the repository with the theme submodule:

```sh
git clone --recurse-submodules git@github.com:emojirades/emojirades-website.git
cd emojirades-website
```

If you already cloned the repository without the theme submodule:

```sh
git submodule update --init --recursive
```

Run the local development server:

```sh
cd emojirades
hugo server
```

Build the production site:

```sh
cd emojirades
hugo --minify
```

The generated site is written to `emojirades/public`.

## Deployment

Pushes to `master` build the site, sync the result to S3, and invalidate the CloudFront cache. The workflow requires these repository secrets:

- `AWS_S3_BUCKET`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `CLOUDFRONT_DISTRIBUTION_ID`
