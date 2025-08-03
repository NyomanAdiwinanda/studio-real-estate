# Studio Real Estate

This repository contains a Sanity Studio project for managing real estate property listings. It provides a content management interface for creating, editing, and publishing property data, including images, pricing, location, and descriptions.

## Features

- **Property schema** for real estate listings, with the following fields:
  - `title` (string): The name of the property. Must be unique.
  - `slug` (auto-generated): URL-friendly identifier, automatically generated from the title and validated for uniqueness.
  - `location` (string): The property's location.
  - `price` (number): The price of the property.
  - `image` (file upload): Upload images of the property, with hotspot support.
  - `description` (rich text): Detailed property description using a rich text editor.
  - `isPublished` (boolean): Controls whether the property is published or not.

## Run The Studio Locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the Sanity Studio:
   ```bash
   npm run dev
   ```
3. Access the studio at `http://localhost:3333` (default)
