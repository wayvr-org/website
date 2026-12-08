---
title: "WayVR - OpenXR/OpenVR Overlay for Wayland and X11"
description: "A lightweight OpenXR/OpenVR overlay for Wayland and X11 Linux desktops. Documentation, downloads, and community resources."
layout: landing
---

<style>
  body {margin: 0 !important;}
</style>

<p style="text-align: center">
  <img class="w_splash_image" alt="WayVR splash image" src="splash.webp" />
</p>

<div class="w_landing_content_parent">
  <div class="w_landing_content w_neon_border">
    <!-- leave for SEO -->
    <h1 class="w_title" style="display:none">WayVR</h1>
    <h3 class="w_desc">A lightweight OpenXR/OpenVR overlay for Wayland and X11 Linux desktops.</h3>
    <img src="screenshot.webp" class="w_landing_screenshot"/>
    <div class="w_landing_buttons">
      <a href="/docs">
        <div class="w_button">
          <img class="w_button_image" src="/icons/documentation.svg"/>
          <span class="w_button_text">Documentation</span>
        </div>
      </a>
      <a href="https://github.com/wayvr-org/wayvr">
        <div class="w_button">
          <img class="w_button_image" src="/icons/github.svg"/>
          <span class="w_button_text">Github</span>
        </div>
      </a>
      <a href="https://git.wayvr.org">
        <div class="w_button">
          <img class="w_button_image" src="/icons/forgejo.svg"/>
          <span class="w_button_text">Forgejo (mirror)</span>
        </div>
      </a>
      <a href="https://opencollective.com/wayvr-org">
        <div class="w_button">
          <img class="w_button_image" src="/icons/donate.svg"/>
          <span class="w_button_text">Support us</span>
        </div>
      </a>
    </div>
    <div style="position: relative">
      <input class="w_install_input" type="radio" name="w_install" id="w-install-script"/>
      <!-- <input class="w_install_input" type="radio" name="w_install" id="w-install-linux"/> -->
      <!-- <input class="w_install_input" type="radio" name="w_install" id="w-install-appimage"/> -->
      <div class="w_landing_buttons">
        <label class="w_landing_button w_landing_button--script" for="w-install-script">
          <span class="w_buttons_horiz">
            <img class="w_button_image" src="/icons/steam_frame.webp"/>
            <img class="w_button_image" src="/tux.webp"/>
          </span>
          <span class="w_button_text">
            Easy installer<br/>
            <b>Steam Frame / Linux</b>
          </span>
        </label>
        <a href="/docs/basics/installation">
          <span class="w_landing_button">
            <span class="w_buttons_horiz">
              <img class="w_button_image" src="/icons/arch.webp"/>
              <img class="w_button_image" src="/icons/gentoo.webp"/>
              <img class="w_button_image" src="/icons/nixos.webp"/>
              <img class="w_button_image" src="/icons/homebrew.webp"/>
            </span>
            <span class="w_button_text">
              <b>Distro packages</b>
            </span>
          </span>
        </a>
        <a href="https://github.com/wayvr-org/wayvr/releases">
          <span class="w_landing_button">
            <img class="w_button_image" src="/appimage.webp"/>
            <span class="w_button_text">
              Download <b>AppImage</b>
            </span>
          </span>
        </a>
        <a href="/docs/basics/building-from-source/">
          <span class="w_landing_button">
            <img class="w_button_image" src="/icons/terminal.svg"/>
            <span class="w_button_text">
              Build <b>from source</b>
            </span>
          </span>
        </a>
      </div>
      <!-- only one panel at least for now -->
      <div class="w_install_panel w_neon_border w_install_panel--script">
        <blockquote class="book-hint note">
          Note: WayVR can only display apps and screens running on the device
          on which it's installed. If you're streaming to the Steam Frame from
          a PC (with e.g. WiVRn) and want to view apps on the PC, you should
          install WayVR on the PC.
        </blockquote>
        <span>
          Download <a href="https://raw.githubusercontent.com/wayvr-org/wayvr/refs/heads/main/install.sh">Installation script</a>, or run this from your terminal:
        </span>
        <code id="code_install_script">curl -fsSl https://wayvr.org/install.sh | bash</code>
        <span>
          <button id="btn_install_script_copy" onclick="copy_to_clipboard(`code_install_script`, `btn_install_script_copy`);">Copy to clipboard</button>
        </span>
        To uninstall:
        <code>curl -fsSl https://wayvr.org/install.sh | bash -s -- --uninstall</code>
      </div>
    </div>
  </div>
</div>
