# nasa-wallpaper-dl

![Rust](https://img.shields.io/badge/built_with-Rust-dea584?logo=rust)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

A lightweight and fast command-line tool written in Rust that scrapes the **NASA Astronomy Picture of the Day (APOD)** calendar and automatically downloads all available images for the current month.

## Features

- **Automatic Monthly Sync:** Fetches all APOD entries for the current month using `reqwest` and regex link matching.
- **Organized Storage:** Automatically creates subdirectories per month (`./images/<current_month>/`).
- **Custom Output Path:** Override the default download destination via CLI flag.

## Usage

### Default Download

Downloads all images for the current month into `./images/<current_month>/`:

```bash
nasa-wallpaper-dl
```

### Custom Output Directory

Use the `-p` flag to specify a custom target directory:

```bash
nasa-wallpaper-dl -p /path_to_my_folder/here/
```

## License

This project is licensed under the MIT License.

> **Note:** All downloaded images are courtesy of NASA's Astronomy Picture of the Day (APOD) and remain subject to the copyright terms of their respective creators.
