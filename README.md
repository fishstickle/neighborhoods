# X-Plane Neighborhood Generator

## NEW UI Available (Windows and Macos)

Download `Neighborhoods.exe` or `Neighborhoods.app` from the [Releases page](https://github.com/fishstickle/neighborhoods/releases)

## ⚠️ Important Disclaimers

### Offline Storage of 3D Tiles

**IMPORTANT:** This tool downloads and converts 3D tiles for offline use in X-Plane. Please be aware of the following:

- **Google Maps Platform Terms of Service:** Using Google Maps 3D Tiles API is subject to [Google Maps Platform Terms of Service](https://cloud.google.com/maps-platform/terms).
- **Caching Policy:** Google's terms generally prohibit pre-fetching, caching, or storing content except as necessary for your application's permitted use.
- **Personal Use:** This tool is provided for educational and personal use. Commercial use or redistribution of downloaded content may violate Google's terms of service.
- **Your Responsibility:** You are responsible for ensuring your use complies with Google's terms and conditions.
- **Data Rights:** All 3D tile data remains the property of Google and its data providers.

**Use this software at your own risk and ensure you comply with all applicable terms of service.**

---

## 📋 Requirements

### System Requirements

- **X-Plane 12** installation
- **Internet connection** for downloading 3D tiles
- **Disk space:** Varies depending on area size and LOD (typically 100MB-2GB per neighborhood)

### Google Maps Platform Requirements

You will need:
1. **Google Account** with billing enabled
2. **Google Cloud Project** with billing account linked
3. **Map Tiles API** and **Maps Static API** enabled
4. **API Key** with Map Tiles API and Maps Static API access

---

## 🔑 Setting Up Google Maps API Key

Follow these step-by-step instructions to obtain your Google Maps API key:

### Step 1: Create a Google Cloud Account

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Sign in with your Google Account (or create one if you don't have one)
3. Accept the terms of service if prompted

### Step 2: Set Up Billing

**⚠️ Note:** Google Maps Platform requires a billing account, but provides a [$200 monthly credit](https://mapsplatform.google.com/pricing/) for most users. Typical usage of this tool should fall within the free tier for personal use.

1. In the Google Cloud Console, click on the **Billing** section in the left sidebar
2. Click **"Add Billing Account"** or **"Manage Billing Accounts"**
3. Follow the prompts to:
   - Enter your billing information (credit card required)
   - Set up a billing account name
   - Accept the billing terms
4. **Important:** Consider setting up [budget alerts](https://cloud.google.com/billing/docs/how-to/budgets) to monitor your usage:
   - Go to **Billing → Budgets & alerts**
   - Create a budget (e.g., $50/month)
   - Set up email alerts at 50%, 90%, and 100% of budget

### Step 3: Create a New Project

1. In the top navigation bar, click on the project dropdown (or "Select a project")
2. Click **"New Project"**
3. Enter a project name (e.g., "XPlane-Neighborhoods")
4. Select your billing account
5. Click **"Create"**
6. Wait for the project to be created (takes a few seconds)

### Step 4: Enable Map Tiles and Maps Static API

1. With your new project selected, go to **APIs & Services → Library**
2. Search for **"Map Tiles API"**
3. Click on **"Map Tiles API"** in the results
4. Click **"Enable"**
5. Wait for the API to be enabled
6. Return to **APIs & Services → Library**
7. Search for **"Maps Static API"**
8. Click **"Maps Static API"** in the results
9. Click **"Enable"**

### Step 5: Create an API Key

1. Go to **APIs & Services → Credentials**
2. Click **"+ Create Credentials"** at the top
3. Select **"API Key"**
4. Your API key will be generated and displayed (e.g., `AIzaSyD...`)

### Step 6: Restrict Your API Key (Recommended)

For security, you should restrict your API key:

1. In the key restriction settings:
   - **Name:** Give it a descriptive name (e.g., "XPlane Neighborhoods Key")

2. **API restrictions:**
   - Select **"Restrict key"**
   - Check **"Map Tiles API"** and **"Maps Static API"** to limit the key's access to only the necessary APIs

3. Click **"Save"**

### Step 7: Copy Your API Key

1. From the **Credentials** page, find your newly created API key
2. Click the **copy icon** to copy it to clipboard
3. Keep this key secure and do not share it publicly

---

## 🚀 Usage

### Command-Line Arguments

#### Windows:

```
./ppmap.exe --xplane-path "<PATH>" --bbox "<LAT,LON,SIZE>" --google-api-key "<KEY>" --lod "<LOD>"
```

#### MacOS:

```
./ppmap.bin --xplane-path "<PATH>" --bbox "<LAT,LON,SIZE>" --google-api-key "<KEY>" --lod "<LOD>"
```

NOTE: If you receive an SSL certificate error, run the following commands BEFORE running the `ppmap.bin` command:

```
export SSL_CERT_FILE=/etc/ssl/cert.pem
export REQUESTS_CA_BUNDLE=/etc/ssl/cert.pem
```

#### Linux:

```
./ppmap --xplane-path "<PATH>" --bbox "<LAT,LON,SIZE>" --google-api-key "<KEY>" --lod "<LOD>"
```

#### Required Arguments

| Argument | Description |
|----------|-------------|
| `--xplane-path` | Full path to your X-Plane 12 installation directory |
| `--bbox` | Bounding box as `latitude,longitude,size_km` (e.g., `37.7749,-122.4194,2`) |
| `--google-api-key` | Your Google Maps API key (or place in a `key` file) |

#### Optional Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `--lod` | Level of detail: `low`, `medium`, `high`, or `ultra` | `low` (20m geo error) |
| `--elevation` | Add an elevation offset in meters (e.g., `--elevation 10`) | `0` |
| `--adj-elevation` | Adjust the elevation offset of existing tiles in the --bbox (doesn't download new tiles) | `0` |

#### LOD (Level of Detail) Explained

The `--lod` parameter controls the quality and file size of generated neighborhoods:

| LOD | Geometric Error | File Size | Performance | Use Case |
|-----|----------------|-----------|-------------|----------|
| `low` | 20 meters | Smallest | Best | Distant views, large areas |
| `medium` | 10 meters | Moderate | Good | General purpose |
| `high` | 8 meters | Large | Fair | Close-up views |
| `ultra` | 5 meters | Very Large | Demanding | Maximum detail |

**Recommendation:** Start with `low` for most use cases. Use `ultra` only for small, specific areas where you need maximum detail.

---

## 🌍 Finding Coordinates

To generate a bbox, you can use the map selector at [https://planepals.app/map-select](https://planepals.app/map-select):

1. Open the [Map Selector](https://planepals.app/map-select)
2. Click on the map to select your desired location
3. Adjust the Box Size at the top right
4. Click **Export** to copy the `latitude,longitude,size_km` string to your clipboard

---

## 📊 Output

The tool generates the following in your X-Plane installation:

1. **Custom Scenery folder:** `Custom Scenery/Neighborhoods_3DTiles/`
2. **OBJ8 files:** 3D objects converted from Google tiles
3. **DDS textures:** Texture atlases for the 3D objects
4. **DSF overlay:** X-Plane scenery definition file with object placements
5. **Earth nav data:** Required for scenery integration

### Scenery Activation

After generation completes:

1. Open X-Plane 12 (to add the new scenery to **scenery_packs.ini**)
2. Edit `scenery_packs.ini` in your X-Plane directory
3. Move the new neighborhood entry undet the **SCENERY_PACK *GLOBAL_AIRPORTS* line for best performance
4. Restart X-Plane to see the new scenery in action

---

## ⚙️ Advanced Configuration

### Performance Tuning

- **Start small:** Test with a 1-2 km area first to gauge performance
- **LOD matters:** `ultra` LOD can generate very large files; use sparingly
- **Combine areas:** Generate multiple small neighborhoods instead of one massive area
- **Clean up:** Remove unused neighborhoods to save disk space

### Troubleshooting

**Error: "Invalid --bbox"**
- Ensure format is `latitude,longitude,size_km` with commas
- Latitude: -90 to 90, Longitude: -180 to 180
- Size in kilometers (positive number)

**Error: API key issues**
- Verify the API key is correct (copy/paste carefully)
- Ensure Map Tiles API is enabled in Google Cloud Console
- Check that billing is set up and active

**No scenery appears in X-Plane:**
- Check X-Plane's **scenery_packs.ini** includes the new neighborhood entry
- Verify the neighborhood folder is in `Custom Scenery/`
- Restart X-Plane after generating new scenery

**Slow generation:**
- Use `low` or `medium` LOD for faster processing
- Reduce the area size (size_km parameter)
- Check your internet connection speed

---

## 📄 License & Credits

This software is provided **as-is, without any warranty**. Use at your own risk.

- **3D Tile Data:** © Google and its data providers
- **X-Plane:** © Laminar Research
- **Tool Author:** Paul Fisher (fishstickle)

### Acknowledgments

- Google Maps Platform for 3D Tiles API
- X-Plane community for OBJ8 format documentation
- Laminar Research for X-Plane SDK

---

## 🤝 Support

For issues, questions, or contributions, please visit:
- GitHub Repository: [https://github.com/fishstickle/neighborhoods](https://github.com/fishstickle/neighborhoods)

---

## 🔄 Version History

- **Current:** Initial public release with Google 3D Tiles integration
- Full X-Plane 12 OBJ8 + DSF generation pipeline
- Multi-platform support (Windows, macOS, Linux)

---

**Happy Flying! ✈️**
