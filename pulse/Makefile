# Pulse build entry points.
#
# This machine has Command Line Tools only (no Xcode). Two CLT 26.5 quirks
# are worked around here:
#   1. Stale PackageDescription private swiftinterfaces break manifest
#      compilation -> SWIFTPM_CUSTOM_LIBS_DIR points at a patched copy
#      (created by `make fix-toolchain`).
#   2. Testing.framework search/runtime paths aren't injected by SwiftPM
#      -> passed explicitly for `make test`.

CLT := /Library/Developer/CommandLineTools
FIX_DIR := $(HOME)/.local/swiftpm-fix
FW := $(CLT)/Library/Developer/Frameworks
TESTLIB := $(CLT)/Library/Developer/usr/lib

# CLT 27 SDK ships SwiftUI's @State as a macro with no plugin in CLT -> build
# fails. Pin the 26.5 SDK when present (binary still runs on macOS 27).
OLD_SDK := $(CLT)/SDKs/MacOSX26.5.sdk
SDKENV := $(if $(wildcard $(OLD_SDK)),SDKROOT=$(OLD_SDK),)

SWIFT := $(SDKENV) SWIFTPM_CUSTOM_LIBS_DIR=$(FIX_DIR) swift
# Default swiftbuild engine fails on CLT 27 ("parsing property list").
BS := --build-system native
TEST_FLAGS := -Xswiftc -F$(FW) -Xlinker -F$(FW) \
	-Xlinker -rpath -Xlinker $(FW) -Xlinker -rpath -Xlinker $(TESTLIB)

.PHONY: build test run release bundle dev-cert sign notarize dmg beta-release clean fix-toolchain

build: fix-toolchain
	$(SWIFT) build $(BS)

test: fix-toolchain
	$(SWIFT) test $(BS) $(TEST_FLAGS)

run: fix-toolchain
	$(SWIFT) run $(BS) Pulse

release: fix-toolchain
	$(SWIFT) build $(BS) -c release

bundle: release
	SDKROOT=$(OLD_SDK) SWIFTPM_CUSTOM_LIBS_DIR=$(FIX_DIR) scripts/bundle.sh

# One-time: create a stable self-signed code-signing identity so local builds
# keep their TCC grants (Full Disk Access / App Management) across rebuilds.
# Without it, ad-hoc builds reset permissions every rebuild and gated features
# like the App Uninstaller can't be tested.
dev-cert:
	scripts/dev-cert.sh

# Developer ID signed, distributable bundle (P0-9). Requires an Apple Developer
# account: SIGN_IDENTITY="Developer ID Application: Name (TEAMID)".
sign:
	@test -n "$(SIGN_IDENTITY)" || { echo "set SIGN_IDENTITY=\"Developer ID Application: ...\""; exit 1; }
	SIGN_IDENTITY="$(SIGN_IDENTITY)" scripts/bundle.sh

# Notarize + staple the signed bundle. Requires a stored notarytool profile:
# xcrun notarytool store-credentials <profile> --apple-id ... --team-id ...
notarize:
	@test -d dist/Pulse.app || { echo "run 'make sign SIGN_IDENTITY=...' first"; exit 1; }
	@test -n "$(NOTARY_PROFILE)" || { echo "set NOTARY_PROFILE=<stored notarytool profile>"; exit 1; }
	ditto -c -k --keepParent dist/Pulse.app dist/Pulse.zip
	xcrun notarytool submit dist/Pulse.zip --keychain-profile "$(NOTARY_PROFILE)" --wait
	xcrun stapler staple dist/Pulse.app
	@echo "Notarized + stapled: dist/Pulse.app"

# Create a distributable DMG. Optional: VERSION=x.y.z make dmg
dmg: bundle
	scripts/dmg.sh $(VERSION)

# Tag + push a GitHub pre-release with the DMG attached.
# Usage: VERSION=0.1.0-beta.1 make beta-release
beta-release: dmg
	@test -n "$(VERSION)" || { echo "set VERSION=x.y.z-beta.N"; exit 1; }
	gh release create "v$(VERSION)" \
		--title "Pulse v$(VERSION)" \
		--notes-file scripts/beta-release-notes.md \
		--prerelease \
		dist/Pulse-$(VERSION).dmg

clean:
	swift package clean 2>/dev/null || rm -rf .build

# Copy ManifestAPI and drop the stale *.private.swiftinterface files.
fix-toolchain:
	@if [ -d "$(CLT)/usr/lib/swift/pm/ManifestAPI" ] && [ ! -d "$(FIX_DIR)/ManifestAPI" ]; then \
		mkdir -p "$(FIX_DIR)"; \
		cp -R "$(CLT)/usr/lib/swift/pm/ManifestAPI" "$(FIX_DIR)/"; \
		rm -f "$(FIX_DIR)"/ManifestAPI/PackageDescription.swiftmodule/*.private.swiftinterface; \
		echo "Patched ManifestAPI installed at $(FIX_DIR)"; \
	fi

# Native terminal CLI. DESTDIR/PREFIX support staged or user-local installs.
PREFIX ?= /usr/local
.PHONY: cli install-cli
cli: fix-toolchain
	$(SWIFT) build --product pulse-cli
	install -d dist/cli
	install -m 755 .build/debug/pulse-cli dist/cli/pulse

install-cli: fix-toolchain
	$(SWIFT) build $(BS) -c release --product pulse-cli
	install -d "$(DESTDIR)$(PREFIX)/bin"
	install -m 755 .build/release/pulse-cli "$(DESTDIR)$(PREFIX)/bin/pulse"

.PHONY: cli-smoke
cli-smoke: cli
	python3 scripts/cli-smoke.py
