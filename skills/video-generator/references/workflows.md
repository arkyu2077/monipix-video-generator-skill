# Monipix AI Video Generator — Specialized Workflows

## 1. Product Showcase & Vertical 9:16 Social Ad

Use when the user provides a product photo or asks for a short product demo, ecommerce spotlight, or vertical Reel/TikTok clip.

1. **Import the product photo first**: Call `upload_video_reference_image` with the attached image or HTTPS URL. Never skip upload and never pass a local file path.
2. **Choose framing and model**:
   - Default to `aspect_ratio: "9:16"` for Reels/Shorts/TikTok or `"16:9"` for storefront hero headers when using models that support explicit image-to-video aspect ratios (`seedance-2-fast`, `seedance-2`, `wan-3`, `veo-3-1`).
   - Note: `seedance-2-5`, `seedance-2-5-flash`, `kling-4`, `kling-4-flash`, `kling-3`, `hailuo-h3`, `hailuo-h3-max`, and `grok-imagine-1-5-lite` derive image-to-video aspect ratio from the uploaded photo — omit `aspect_ratio` for those models.
   - Pick `grok-imagine-1-5-lite` (from 5–7 credits) for a rapid test pass, `seedance-2-fast` or `wan-3` when explicit `9:16` framing override is needed with native audio, or `kling-4` / `seedance-2-5` for final flagship delivery matching the source photo's aspect ratio.
3. **Structure a single clean shot**:
   - Anchor on the uploaded product's exact silhouette, material, and colors.
   - Pick **one** camera move (`orbit`, `push_in`, or `smooth` hero reveal) with realistic studio or lifestyle lighting.
   - Avoid requesting rendered text overlays, price badges, or fine small-print logos inside the video frame.
4. **Post-generation fidelity note**: Briefly remind the user to verify product shape, packaging, logos, and labels before publishing an ad.

## 2. Draft-First → Flagship-Final Workflow

Use when the user is still exploring creative direction, camera motion, or pacing and wants to avoid spending high credits on an untested prompt.

1. **Draft pass (5–7 credits)**:
   - Text-to-video: `grok-imagine` (`6s`, `480p`, 6 credits).
   - Image-to-video or audio draft: `grok-imagine-1-5-lite` (`4s` or `6s`, `480p`, 5–7 credits).
2. **Review & refine**: Adjust subject action, lighting direction, and camera movement based on the draft clip.
3. **Final render**: Once the user confirms the direction, quote or render with their chosen flagship model (`seedance-2-5`, `kling-4`, `wan-3`, `veo-3-1`, or `hailuo-h3` 2K) only after they request it.
