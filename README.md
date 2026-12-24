# SeeDevice website

Website for SeeDevice. It is plain HTML, CSS and JavaScript, so there is nothing to build or install.

## Files

| Path | What it holds |
|---|---|
| `index.html` | All pages, styles and code. News, jobs and applications are lists near the start of the script. |
| `posts.json` | Full text of the blog articles |
| `img/` | Pictures and logo |
| `vid/` | Demo videos |

## Preview on your computer

Blog articles load from `posts.json`, so open the site through a local server:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages

1. Open the repository on GitHub and go to **Settings > Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Choose the `main` branch and the `/ (root)` folder, then save.

## Contact form

The form does not send email yet. Set `SEND_URL` in `index.html` to the address of a form service that accepts file attachments. Until then, visitors are told that the message was not sent and can open it in their own email app.

## Photo credit

`img/mission-dallas.jpg` (About page): Dallas skyline at dusk, 2014, cropped and toned. The Lyda Hill Texas Collection of Photographs in Carol M. Highsmith's America Project, Library of Congress, Prints and Photographs Division. The Library knows of no copyright restrictions on its use. Source: https://www.loc.gov/item/2014632844/
