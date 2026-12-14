# Oakley's Arch Linux Install Guide

A lightweight, static, JavaScript-free installation guide for a manual Arch Linux setup on a Lenovo IdeaPad Slim 1i.

## View locally

Open `index.html` in a browser, or use a text browser such as Lynx.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub Pages will publish the site at the URL shown on that settings page.

## Important

This guide includes destructive disk commands. Verify the target NVMe device with `lsblk` before proceeding. The intended layout is a 1 GiB EFI partition, a 165.5 GiB Btrfs partition with `@`, `@home`, and `@var` subvolumes, an 8 GiB swap partition, and approximately 64 GiB left unallocated.
