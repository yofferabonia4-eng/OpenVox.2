
# OpenVox.2#include "../Source/PluginProcessor.h"
#include <cstdio>
int main()
{
    juce::ScopedJuceInitialiser_GUI init;
    OpenVoxAudioProcessor p;
    p.setPlayConfigDetails (2, 2, 48000.0, 512);
    p.prepareToPlay (48000.0, 512);
    int bad = 0;
    for (int preset = 0; preset < OpenVoxAudioProcessor::getNumPresets(); ++preset)
    {
        p.loadPreset (preset);
        double phase = 0; float peak = 0;
        for (int b = 0; b < 400; ++b)
        {
            juce::AudioBuffer<float> buf (2, 512); juce::MidiBuffer m;
            for (int i = 0; i < 512; ++i)
            {
                float env = (b % 100 < 60) ? 0.5f : 0.0f;
                float s = env * (std::sin (phase) + 0.4f * std::sin (phase * 7.3));
                float noise = (b % 100 > 20 && b % 100 < 30) ? 0.2f * (float) (rand() / (double) RAND_MAX - 0.5) : 0.f;
                phase += 2 * 3.14159265 * 220.0 / 48000.0;
                buf.setSample (0, i, s + noise); buf.setSample (1, i, s + noise);
            }
            p.processBlock (buf, m);
            for (int c = 0; c < 2; ++c) for (int i = 0; i < 512; ++i)
            {
                float v = buf.getSample (c, i);
                if (! std::isfinite (v)) ++bad;
                peak = std::max (peak, std::abs (v));
            }
        }
        std::printf ("%-15s peak=%.3f\n", OpenVoxAudioProcessor::getPresetName (preset).toRawUTF8(), peak);
    }
    std::printf ("prompt: %s\n", p.applyPrompt ("dark wide gritty with reverb").toRawUTF8());
    std::printf ("non-finite samples: %d\n", bad);
    return bad;
}

name: Build
on: [push, pull_request, workflow_dispatch]

jobs:
  build:
    strategy:
      fail-fast: false
      matrix:
        os: [windows-latest, macos-latest, ubuntu-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - name: Linux dependencies
        if: runner.os == 'Linux'
        run: |
          sudo apt-get update
          sudo apt-get install -y libasound2-dev libfreetype-dev libfontconfig1-dev libx11-dev \
            libxcomposite-dev libxcursor-dev libxext-dev libxinerama-dev libxrandr-dev \
            libxrender-dev libgl1-mesa-dev libcurl4-openssl-dev
      - name: Configure
        run: cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
      - name: Build
        run: cmake --build build --config Release -j 4
      - uses: actions/upload-artifact@v4
        with:
          name: OpenVox-${{ runner.os }}
          path: build/OpenVox_artefacts/Release/

# OpenVox

A free, open-source vocal chain plugin (VST3 / AU / Standalone) built with [JUCE](https://juce.com).
One window, the whole vocal chain in a sensible order, plus presets and a text box to describe the sound you want.

Original code. Inspired by the "all-in-one vocal chain" concept; it is **not affiliated with, derived from, or a copy of any commercial plugin**.
Preset names are generic on purpose.

## Signal chain

Gate → Low-cut + 3-band EQ → Compressor (+makeup) → De-esser → Drive (tanh saturation) →
Double (stereo doubler) → Chorus → Delay (filtered feedback) → Reverb → Output gain → Limiter

## Text prompt ("describe the sound")

Type words like `dark wide gritty reverb` or `tight bright dry` and press **Build**.
It's an offline keyword mapper (no AI, no network): each keyword nudges a few parameters from the current settings.
See `OpenVoxAudioProcessor::applyPrompt` to add your own words.

## Build

Requires CMake 3.22+ and a C++17 compiler. JUCE is downloaded automatically.

    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build --config Release

Output: `build/OpenVox_artefacts/Release/` (VST3, Standalone, and AU on macOS).
Copy the `.vst3` to `C:\Program Files\Common Files\VST3` (Windows) or `/Library/Audio/Plug-Ins/VST3` (macOS), then rescan in your DAW.

Linux needs: `libasound2-dev libfreetype-dev libfontconfig1-dev libx11-dev libxcomposite-dev libxcursor-dev libxext-dev libxinerama-dev libxrandr-dev libxrender-dev libgl1-mesa-dev`.

No Mac/Windows machine? Push to GitHub: the included Actions workflow builds all three OSes and uploads the plugins as artifacts.

## Roadmap / ideas

- Pitch correction ("Tune"): pitch detection (YIN) + PSOLA or phase-vocoder shifting
- "Haze" module, drag-to-reorder rack, bypass per module
- Real true-peak limiter (lookahead + oversampling)
- Smarter prompt: optional local LLM or API call that returns parameter JSON
- Parameter smoothing everywhere, undo/A-B compare, preset save/load files
- Run `pluginval` (strictness 5+) in CI

## License

JUCE is dual-licensed (GPLv3 / commercial), so distributing this under **GPLv3** is the simplest option.
Add a `LICENSE` file with the GPLv3 text from https://www.gnu.org/licenses/gpl-3.0.txt before publishing.

cmake_minimum_required(VERSION 3.22)
project(OpenVox VERSION 0.1.0)

include(FetchContent)
FetchContent_Declare(JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.6
    GIT_SHALLOW ON)
FetchContent_MakeAvailable(JUCE)

set(OPENVOX_FORMATS VST3 Standalone)
if(APPLE)
    list(APPEND OPENVOX_FORMATS AU)
endif()

juce_add_plugin(OpenVox
    COMPANY_NAME "OpenVox"
    PLUGIN_MANUFACTURER_CODE Opvx
    PLUGIN_CODE Ovox
    FORMATS ${OPENVOX_FORMATS}
    PRODUCT_NAME "OpenVox"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE)

target_sources(OpenVox PRIVATE
    Source/PluginProcessor.cpp
    Source/PluginEditor.cpp)

target_compile_definitions(OpenVox PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0)

target_link_libraries(OpenVox
    PRIVATE juce::juce_audio_utils juce::juce_dsp
    PUBLIC juce::juce_recommended_config_flags
           juce::juce_recommended_lto_flags
           juce::juce_recommended_warning_flags)

build/
*.o

#include "PluginEditor.h"

namespace
{
const juce::Colour kBg      { 0xff0f0f0f };
const juce::Colour kPanel   { 0xff181818 };
const juce::Colour kAccent  { 0xffff8a3d };
}

OpenVoxAudioProcessorEditor::OpenVoxAudioProcessorEditor (OpenVoxAudioProcessor& p)
    : AudioProcessorEditor (&p), proc (p)
{
    laf.setColour (juce::Slider::rotarySliderFillColourId, kAccent);
    laf.setColour (juce::Slider::rotarySliderOutlineColourId, juce::Colour (0xff2c2c2c));
    laf.setColour (juce::Slider::thumbColourId, juce::Colours::white);
    laf.setColour (juce::Slider::textBoxTextColourId, juce::Colours::white);
    laf.setColour (juce::Slider::textBoxOutlineColourId, juce::Colours::transparentBlack);
    laf.setColour (juce::Label::textColourId, juce::Colour (0xffaaaaaa));
    laf.setColour (juce::TextButton::buttonColourId, kAccent);
    laf.setColour (juce::TextButton::textColourOffId, juce::Colours::black);
    setLookAndFeel (&laf);

    struct Def { const char* section; int row; std::vector<std::pair<const char*, const char*>> knobs; };
    const std::vector<Def> defs = {
        { "Gate", 0, { {"gate_thresh","Thresh"}, {"gate_release","Release"} } },
        { "EQ", 0, { {"hpf","Low cut"}, {"eq_low","Low"}, {"eq_pres","Presence"}, {"eq_air","Air"} } },
        { "Compressor", 0, { {"comp_thresh","Thresh"}, {"comp_ratio","Ratio"}, {"comp_attack","Attack"},
                             {"comp_release","Release"}, {"comp_makeup","Makeup"} } },
        { "De-ess", 0, { {"deess_amt","Amount"}, {"deess_freq","Freq"} } },
        { "Drive", 0, { {"drive_db","Drive"}, {"drive_mix","Mix"} } },
        { "Double", 1, { {"dbl_mix","Mix"} } },
        { "Chorus", 1, { {"cho_mix","Mix"}, {"cho_rate","Rate"}, {"cho_depth","Depth"} } },
        { "Delay", 1, { {"dly_time","Time"}, {"dly_fb","Feedback"}, {"dly_mix","Mix"} } },
        { "Reverb", 1, { {"rev_size","Size"}, {"rev_damp","Damp"}, {"rev_mix","Mix"} } },
        { "Output", 1, { {"lim_ceil","Ceiling"}, {"out_gain","Gain"} } },
    };

    for (auto& d : defs)
    {
        auto s = std::make_unique<Section>();
        s->name = d.section; s->row = d.row;
        for (auto& [id, text] : d.knobs)
        {
            auto k = std::make_unique<Knob>();
            k->slider.setSliderStyle (juce::Slider::RotaryHorizontalVerticalDrag);
            k->slider.setTextBoxStyle (juce::Slider::TextBoxBelow, false, 72, 16);
            k->label.setText (text, juce::dontSendNotification);
            k->label.setJustificationType (juce::Justification::centred);
            k->label.setFont (juce::FontOptions (12.0f));
            k->attach = std::make_unique<juce::AudioProcessorValueTreeState::SliderAttachment> (proc.apvts, id, k->slider);
            addAndMakeVisible (k->slider);
            addAndMakeVisible (k->label);
            s->knobs.push_back (std::move (k));
        }
        sections.push_back (std::move (s));
    }

    for (int i = 0; i < OpenVoxAudioProcessor::getNumPresets(); ++i)
        presetBox.addItem (OpenVoxAudioProcessor::getPresetName (i), i + 1);
    presetBox.setTextWhenNothingSelected ("Presets");
    presetBox.onChange = [this] { proc.loadPreset (presetBox.getSelectedId() - 1); status.setText ({}, juce::dontSendNotification); };
    addAndMakeVisible (presetBox);

    promptBox.setTextToShowWhenEmpty ("Describe the sound: dark, wide, lots of reverb, gritty...", juce::Colours::grey);
    promptBox.setColour (juce::TextEditor::backgroundColourId, kPanel);
    promptBox.setColour (juce::TextEditor::outlineColourId, juce::Colour (0xff333333));
    promptBox.onReturnKey = [this] { runPrompt(); };
    addAndMakeVisible (promptBox);

    buildButton.onClick = [this] { runPrompt(); };
    addAndMakeVisible (buildButton);

    status.setColour (juce::Label::textColourId, kAccent);
    addAndMakeVisible (status);

    setSize (1180, 480);
}

OpenVoxAudioProcessorEditor::~OpenVoxAudioProcessorEditor() { setLookAndFeel (nullptr); }

void OpenVoxAudioProcessorEditor::runPrompt()
{
    status.setText (proc.applyPrompt (promptBox.getText()), juce::dontSendNotification);
}

void OpenVoxAudioProcessorEditor::paint (juce::Graphics& g)
{
    g.fillAll (kBg);
    g.setColour (kAccent);
    g.setFont (juce::FontOptions (26.0f, juce::Font::bold));
    g.drawText ("OpenVox", 18, 12, 160, 36, juce::Justification::centredLeft);

    for (auto& s : sections)
    {
        g.setColour (kPanel);
        g.fillRoundedRectangle (s->bounds.toFloat(), 8.0f);
        g.setColour (juce::Colour (0xff2c2c2c));
        g.drawRoundedRectangle (s->bounds.toFloat().reduced (0.5f), 8.0f, 1.0f);
        g.setColour (juce::Colour (0xff888888));
        g.setFont (juce::FontOptions (12.0f, juce::Font::bold));
        g.drawText (s->name.toUpperCase(), s->bounds.withHeight (24).reduced (10, 0), juce::Justification::centredLeft);
    }
}

void OpenVoxAudioProcessorEditor::resized()
{
    auto r = getLocalBounds().reduced (14);

    auto top = r.removeFromTop (40);
    top.removeFromLeft (170);
    presetBox.setBounds (top.removeFromLeft (180).reduced (0, 6));
    top.removeFromLeft (10);
    buildButton.setBounds (top.removeFromRight (80).reduced (0, 6));
    top.removeFromRight (8);
    promptBox.setBounds (top.reduced (0, 6));

    status.setBounds (r.removeFromBottom (22));
    r.removeFromTop (6);

    const int rowH = r.getHeight() / 2;
    for (int row = 0; row < 2; ++row)
    {
        auto rowR = row == 0 ? r.removeFromTop (rowH) : r;
        rowR = rowR.reduced (0, 4);

        int total = 0;
        for (auto& s : sections) if (s->row == row) total += (int) s->knobs.size();

        int x = rowR.getX();
        for (auto& s : sections)
        {
            if (s->row != row) continue;
            const int w = rowR.getWidth() * (int) s->knobs.size() / total;
            s->bounds = { x, rowR.getY(), w, rowR.getHeight() };
            auto inner = s->bounds.reduced (6, 0);
            inner.removeFromTop (26);
            inner.removeFromBottom (6);
            const int kw = inner.getWidth() / (int) s->knobs.size();
            for (auto& k : s->knobs)
            {
                auto cell = inner.removeFromLeft (kw);
                k->label.setBounds (cell.removeFromBottom (16));
                k->slider.setBounds (cell);
            }
            x += w + 0;
        }
    }
    // small gaps between panels
    for (auto& s : sections) s->bounds = s->bounds.reduced (3, 0);
    repaint();
}

#pragma once
#include "PluginProcessor.h"

class OpenVoxAudioProcessorEditor : public juce::AudioProcessorEditor
{
public:
    explicit OpenVoxAudioProcessorEditor (OpenVoxAudioProcessor&);
    ~OpenVoxAudioProcessorEditor() override;
    void paint (juce::Graphics&) override;
    void resized() override;

private:
    struct Knob
    {
        juce::Slider slider;
        juce::Label label;
        std::unique_ptr<juce::AudioProcessorValueTreeState::SliderAttachment> attach;
    };
    struct Section
    {
        juce::String name;
        int row = 0;
        std::vector<std::unique_ptr<Knob>> knobs;
        juce::Rectangle<int> bounds;
    };

    OpenVoxAudioProcessor& proc;
    juce::LookAndFeel_V4 laf;
    std::vector<std::unique_ptr<Section>> sections;
    juce::ComboBox presetBox;
    juce::TextEditor promptBox;
    juce::TextButton buildButton { "Build" };
    juce::Label status;

    void runPrompt();

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (OpenVoxAudioProcessorEditor)
};

#pragma once
#include <juce_audio_processors/juce_audio_processors.h>
#include <juce_dsp/juce_dsp.h>

// Small circular delay line with linear interpolation.
struct DelayBuf
{
    std::vector<float> buf;
    int w = 0;
    void prepare (int maxSamples) { buf.assign ((size_t) maxSamples + 4, 0.0f); w = 0; }
    void write (float x) { buf[(size_t) w] = x; if (++w >= (int) buf.size()) w = 0; }
    float read (float d) const
    {
        const int n = (int) buf.size();
        float rp = (float) w - d;
        while (rp < 0.0f) rp += (float) n;
        int i0 = (int) rp; float f = rp - (float) i0;
        if (i0 >= n) i0 -= n;
        int i1 = i0 + 1; if (i1 >= n) i1 = 0;
        return buf[(size_t) i0] * (1.0f - f) + buf[(size_t) i1] * f;
    }
};

class OpenVoxAudioProcessor : public juce::AudioProcessor
{
public:
    OpenVoxAudioProcessor();
    ~OpenVoxAudioProcessor() override = default;

    void prepareToPlay (double sampleRate, int samplesPerBlock) override;
    void releaseResources() override {}
    bool isBusesLayoutSupported (const BusesLayout&) const override;
    void processBlock (juce::AudioBuffer<float>&, juce::MidiBuffer&) override;

    juce::AudioProcessorEditor* createEditor() override;
    bool hasEditor() const override { return true; }

    const juce::String getName() const override { return "OpenVox"; }
    bool acceptsMidi() const override { return false; }
    bool producesMidi() const override { return false; }
    bool isMidiEffect() const override { return false; }
    double getTailLengthSeconds() const override { return 4.0; }

    int getNumPrograms() override { return 1; }
    int getCurrentProgram() override { return 0; }
    void setCurrentProgram (int) override {}
    const juce::String getProgramName (int) override { return {}; }
    void changeProgramName (int, const juce::String&) override {}

    void getStateInformation (juce::MemoryBlock&) override;
    void setStateInformation (const void*, int) override;

    static juce::AudioProcessorValueTreeState::ParameterLayout createLayout();
    juce::AudioProcessorValueTreeState apvts;

    // Presets and the text prompt ("dark wide reverb")
    static int getNumPresets();
    static juce::String getPresetName (int index);
    void loadPreset (int index);
    juce::String applyPrompt (const juce::String& text);

private:
    float get (const char* id) const { return apvts.getRawParameterValue (id)->load(); }
    void setParam (const juce::String& id, float value);
    void nudge (const juce::String& id, float delta);

    using Filter = juce::dsp::IIR::Filter<float>;
    using Coeffs = juce::dsp::IIR::Coefficients<float>;

    void processGate (juce::AudioBuffer<float>&);
    void processDeEss (juce::AudioBuffer<float>&);
    void processDrive (juce::AudioBuffer<float>&);
    void processDouble (juce::AudioBuffer<float>&);
    void processDelay (juce::AudioBuffer<float>&);
    void updateEq();

    double sr = 44100.0;

    juce::dsp::ProcessorDuplicator<Filter, Coeffs> hpf, lowShelf, presence, airShelf;
    float lastHpf = -1.f, lastLow = 1e9f, lastPres = 1e9f, lastAir = 1e9f;

    juce::dsp::Compressor<float> comp;
    juce::dsp::Gain<float> makeup, outGain;
    juce::dsp::Chorus<float> chorus;
    juce::dsp::Reverb reverb;
    juce::dsp::Limiter<float> limiter;

    // gate
    float gateEnv = 0.f, gateGain = 1.f;
    // de-esser
    Filter dsHp[2];
    float dsEnv = 0.f, lastDsFreq = -1.f;
    // doubler
    DelayBuf dbl[2];
    float dblPhase = 0.f;
    // delay
    DelayBuf dly[2];
    float dlyLp[2] { 0.f, 0.f };
    juce::SmoothedValue<float> dlyTime;

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (OpenVoxAudioProcessor)
};

#include "PluginProcessor.h"
#include "PluginEditor.h"

//==============================================================================
// Parameters
//==============================================================================
juce::AudioProcessorValueTreeState::ParameterLayout OpenVoxAudioProcessor::createLayout()
{
    std::vector<std::unique_ptr<juce::RangedAudioParameter>> p;

    auto add = [&p] (const char* id, const char* name, float lo, float hi, float def,
                     const char* unit = "", float skew = 1.0f)
    {
        const int dec = hi >= 100.0f ? 0 : (hi - lo >= 10.0f ? 1 : 2);
        juce::NormalisableRange<float> range (lo, hi, 0.0f, skew);
        p.push_back (std::make_unique<juce::AudioParameterFloat> (
            juce::ParameterID { id, 1 }, name, range, def,
            juce::AudioParameterFloatAttributes()
                .withLabel (unit)
                .withStringFromValueFunction ([dec] (float v, int) { return juce::String (v, dec); })));
    };

    add ("gate_thresh",  "Gate Threshold",  -80.f, 0.f,  -80.f, " dB");
    add ("gate_release", "Gate Release",     10.f, 500.f, 120.f, " ms", 0.5f);

    add ("hpf",          "Low Cut",          20.f, 400.f,  80.f, " Hz", 0.5f);
    add ("eq_low",       "EQ Low",          -12.f, 12.f,   0.f, " dB");
    add ("eq_pres",      "EQ Presence",     -12.f, 12.f,   0.f, " dB");
    add ("eq_air",       "EQ Air",          -12.f, 12.f,   0.f, " dB");

    add ("comp_thresh",  "Comp Threshold",  -40.f, 0.f,  -18.f, " dB");
    add ("comp_ratio",   "Comp Ratio",        1.f, 20.f,   3.f, ":1", 0.5f);
    add ("comp_attack",  "Comp Attack",       0.1f, 100.f, 8.f, " ms", 0.4f);
    add ("comp_release", "Comp Release",     10.f, 500.f, 120.f, " ms", 0.5f);
    add ("comp_makeup",  "Comp Makeup",       0.f, 18.f,   3.f, " dB");

    add ("deess_amt",    "De-ess Amount",     0.f, 1.f,    0.4f);
    add ("deess_freq",   "De-ess Frequency", 4000.f, 10000.f, 7000.f, " Hz");

    add ("drive_db",     "Drive",             0.f, 24.f,   3.f, " dB");
    add ("drive_mix",    "Drive Mix",         0.f, 1.f,    0.f);

    add ("dbl_mix",      "Double Mix",        0.f, 1.f,    0.f);

    add ("cho_mix",      "Chorus Mix",        0.f, 1.f,    0.f);
    add ("cho_rate",     "Chorus Rate",       0.1f, 5.f,   0.8f, " Hz");
    add ("cho_depth",    "Chorus Depth",      0.f, 1.f,    0.3f);

    add ("dly_time",     "Delay Time",       40.f, 1000.f, 280.f, " ms", 0.5f);
    add ("dly_fb",       "Delay Feedback",    0.f, 0.9f,   0.3f);
    add ("dly_mix",      "Delay Mix",         0.f, 1.f,    0.f);

    add ("rev_size",     "Reverb Size",       0.f, 1.f,    0.5f);
    add ("rev_damp",     "Reverb Damping",    0.f, 1.f,    0.5f);
    add ("rev_mix",      "Reverb Mix",        0.f, 1.f,    0.1f);

    add ("lim_ceil",     "Limiter Ceiling", -12.f, 0.f,   -1.f, " dB");
    add ("out_gain",     "Output Gain",     -24.f, 12.f,   0.f, " dB");

    return { p.begin(), p.end() };
}

//==============================================================================
OpenVoxAudioProcessor::OpenVoxAudioProcessor()
    : AudioProcessor (BusesProperties()
                          .withInput  ("Input",  juce::AudioChannelSet::stereo(), true)
                          .withOutput ("Output", juce::AudioChannelSet::stereo(), true)),
      apvts (*this, nullptr, "OPENVOX", createLayout())
{
}

bool OpenVoxAudioProcessor::isBusesLayoutSupported (const BusesLayout& l) const
{
    const auto out = l.getMainOutputChannelSet();
    if (out != juce::AudioChannelSet::mono() && out != juce::AudioChannelSet::stereo())
        return false;
    return out == l.getMainInputChannelSet();
}

void OpenVoxAudioProcessor::prepareToPlay (double sampleRate, int samplesPerBlock)
{
    sr = sampleRate;
    juce::dsp::ProcessSpec spec { sampleRate, (juce::uint32) samplesPerBlock,
                                  (juce::uint32) juce::jmax (1, getTotalNumOutputChannels()) };

    for (auto* f : { &hpf, &lowShelf, &presence, &airShelf })
    {
        f->prepare (spec);
        f->reset();
    }
    lastHpf = -1.f; lastLow = lastPres = lastAir = 1e9f;

    comp.prepare (spec);
    makeup.prepare (spec);
    outGain.prepare (spec);
    chorus.prepare (spec);
    reverb.prepare (spec);
    limiter.prepare (spec);
    makeup.setRampDurationSeconds (0.02);
    outGain.setRampDurationSeconds (0.02);

    gateEnv = 0.f; gateGain = 1.f; dsEnv = 0.f; lastDsFreq = -1.f;
    for (auto& f : dsHp) f.reset();
    for (int c = 0; c < 2; ++c)
    {
        dbl[c].prepare ((int) (sr * 0.06));
        dly[c].prepare ((int) (sr * 1.1));
        dlyLp[c] = 0.f;
    }
    dblPhase = 0.f;
    dlyTime.reset (sr, 0.08);
    dlyTime.setCurrentAndTargetValue (get ("dly_time"));
}

//==============================================================================
void OpenVoxAudioProcessor::updateEq()
{
    const float f = get ("hpf"), l = get ("eq_low"), pr = get ("eq_pres"), a = get ("eq_air");
    if (f != lastHpf)   { *hpf.state = *Coeffs::makeHighPass (sr, f); lastHpf = f; }
    if (l != lastLow)   { *lowShelf.state = *Coeffs::makeLowShelf (sr, 200.f, 0.7f, juce::Decibels::decibelsToGain (l)); lastLow = l; }
    if (pr != lastPres) { *presence.state = *Coeffs::makePeakFilter (sr, 3500.f, 0.8f, juce::Decibels::decibelsToGain (pr)); lastPres = pr; }
    if (a != lastAir)   { *airShelf.state = *Coeffs::makeHighShelf (sr, 10000.f, 0.7f, juce::Decibels::decibelsToGain (a)); lastAir = a; }
}

void OpenVoxAudioProcessor::processGate (juce::AudioBuffer<float>& buf)
{
    const float thrDb = get ("gate_thresh");
    if (thrDb <= -79.5f) { gateGain = 1.f; return; }

    const float thr = juce::Decibels::decibelsToGain (thrDb);
    const float envRel  = std::exp (-1.0f / (0.03f * (float) sr));
    const float openCo  = 1.0f - std::exp (-1.0f / (0.002f * (float) sr));
    const float closeCo = 1.0f - std::exp (-1.0f / (get ("gate_release") * 0.001f * (float) sr));
    const int nCh = buf.getNumChannels(), n = buf.getNumSamples();

    for (int i = 0; i < n; ++i)
    {
        float peak = 0.f;
        for (int c = 0; c < nCh; ++c) peak = juce::jmax (peak, std::abs (buf.getReadPointer (c)[i]));
        gateEnv = peak > gateEnv ? peak : gateEnv * envRel;
        const float target = gateEnv > thr ? 1.f : 0.f;
        gateGain += (target - gateGain) * (target > gateGain ? openCo : closeCo);
        for (int c = 0; c < nCh; ++c) buf.getWritePointer (c)[i] *= gateGain;
    }
}

void OpenVoxAudioProcessor::processDeEss (juce::AudioBuffer<float>& buf)
{
    const float amt = get ("deess_amt");
    if (amt < 0.01f) return;

    const float freq = get ("deess_freq");
    if (freq != lastDsFreq)
    {
        for (auto& f : dsHp) f.coefficients = Coeffs::makeHighPass (sr, freq, 0.7f);
        lastDsFreq = freq;
    }

    const float thr = juce::Decibels::decibelsToGain (-30.f);
    const float atk = 1.0f - std::exp (-1.0f / (0.0005f * (float) sr));
    const float rel = 1.0f - std::exp (-1.0f / (0.04f   * (float) sr));
    const int nCh = juce::jmin (2, buf.getNumChannels()), n = buf.getNumSamples();

    for (int i = 0; i < n; ++i)
    {
        float high[2] = { 0.f, 0.f }, peak = 0.f;
        for (int c = 0; c < nCh; ++c)
        {
            high[c] = dsHp[c].processSample (buf.getReadPointer (c)[i]);
            peak = juce::jmax (peak, std::abs (high[c]));
        }
        dsEnv += (peak - dsEnv) * (peak > dsEnv ? atk : rel);
        const float gr = dsEnv > thr ? std::pow (thr / dsEnv, amt) : 1.f;
        for (int c = 0; c < nCh; ++c)
        {
            float* d = buf.getWritePointer (c);
            d[i] = (d[i] - high[c]) + high[c] * gr;   // only the sibilant band is reduced
        }
    }
}

void OpenVoxAudioProcessor::processDrive (juce::AudioBuffer<float>& buf)
{
    const float mix = get ("drive_mix");
    if (mix < 0.001f) return;
    const float g = juce::Decibels::decibelsToGain (get ("drive_db"));
    const float comp_ = 1.0f / std::sqrt (g);
    for (int c = 0; c < buf.getNumChannels(); ++c)
    {
        auto* d = buf.getWritePointer (c);
        for (int i = 0; i < buf.getNumSamples(); ++i)
            d[i] = d[i] * (1.f - mix) + std::tanh (d[i] * g) * comp_ * mix;
    }
}

void OpenVoxAudioProcessor::processDouble (juce::AudioBuffer<float>& buf)
{
    const float mix = get ("dbl_mix");
    if (mix < 0.001f) return;
    const int nCh = juce::jmin (2, buf.getNumChannels()), n = buf.getNumSamples();
    const float baseMs[2] = { 17.f, 26.f };
    const float inc = juce::MathConstants<float>::twoPi * 0.35f / (float) sr;

    for (int i = 0; i < n; ++i)
    {
        const float lfo = std::sin (dblPhase);
        dblPhase += inc; if (dblPhase > juce::MathConstants<float>::twoPi) dblPhase -= juce::MathConstants<float>::twoPi;
        for (int c = 0; c < nCh; ++c)
        {
            auto* d = buf.getWritePointer (c);
            const float ms = baseMs[c] + 1.5f * (c == 0 ? lfo : -lfo);
            const float wet = dbl[c].read (ms * 0.001f * (float) sr);
            dbl[c].write (d[i]);
            d[i] += wet * mix * 0.8f;
        }
    }
}

void OpenVoxAudioProcessor::processDelay (juce::AudioBuffer<float>& buf)
{
    const float mix = get ("dly_mix"), fb = get ("dly_fb");
    dlyTime.setTargetValue (get ("dly_time"));
    if (mix < 0.001f) { dlyTime.skip (buf.getNumSamples()); return; }

    const int nCh = juce::jmin (2, buf.getNumChannels()), n = buf.getNumSamples();
    for (int i = 0; i < n; ++i)
    {
        const float t = dlyTime.getNextValue() * 0.001f * (float) sr;
        for (int c = 0; c < nCh; ++c)
        {
            auto* d = buf.getWritePointer (c);
            const float tap = dly[c].read (c == 0 ? t : t * 1.07f);   // slight stereo offset
            dlyLp[c] += 0.35f * (tap - dlyLp[c]);                       // darker repeats
            dly[c].write (d[i] + dlyLp[c] * fb);
            d[i] += tap * mix;
        }
    }
}

//==============================================================================
void OpenVoxAudioProcessor::processBlock (juce::AudioBuffer<float>& buffer, juce::MidiBuffer&)
{
    juce::ScopedNoDenormals noDenormals;
    for (int c = getTotalNumInputChannels(); c < getTotalNumOutputChannels(); ++c)
        buffer.clear (c, 0, buffer.getNumSamples());

    juce::dsp::AudioBlock<float> block (buffer);
    juce::dsp::ProcessContextReplacing<float> ctx (block);

    // 1. Gate
    processGate (buffer);

    // 2. EQ
    updateEq();
    hpf.process (ctx); lowShelf.process (ctx); presence.process (ctx); airShelf.process (ctx);

    // 3. Compressor
    comp.setThreshold (get ("comp_thresh"));
    comp.setRatio (get ("comp_ratio"));
    comp.setAttack (get ("comp_attack"));
    comp.setRelease (get ("comp_release"));
    comp.process (ctx);
    makeup.setGainDecibels (get ("comp_makeup"));
    makeup.process (ctx);

    // 4. De-esser, 5. Drive
    processDeEss (buffer);
    processDrive (buffer);

    // 6. Space / width
    processDouble (buffer);

    if (const float m = get ("cho_mix"); m > 0.001f)
    {
        chorus.setRate (get ("cho_rate"));
        chorus.setDepth (get ("cho_depth"));
        chorus.setCentreDelay (7.0f);
        chorus.setFeedback (0.0f);
        chorus.setMix (m * 0.6f);
        chorus.process (ctx);
    }

    processDelay (buffer);

    if (const float m = get ("rev_mix"); m > 0.001f)
    {
        juce::dsp::Reverb::Parameters rp;
        rp.roomSize = get ("rev_size");
        rp.damping  = get ("rev_damp");
        rp.wetLevel = m * 0.5f;
        rp.dryLevel = 1.0f;
        rp.width    = 1.0f;
        reverb.setParameters (rp);
        reverb.process (ctx);
    }

    // 7. Output
    outGain.setGainDecibels (get ("out_gain"));
    outGain.process (ctx);
    limiter.setThreshold (get ("lim_ceil"));
    limiter.setRelease (60.0f);
    limiter.process (ctx);

    // The JUCE limiter can overshoot slightly, so guarantee the ceiling with a final clip.
    const float ceil = juce::Decibels::decibelsToGain (get ("lim_ceil"));
    for (int c = 0; c < buffer.getNumChannels(); ++c)
    {
        auto* d = buffer.getWritePointer (c);
        for (int i = 0; i < buffer.getNumSamples(); ++i)
            d[i] = juce::jlimit (-ceil, ceil, d[i]);
    }
}

//==============================================================================
// Presets + text prompt
//==============================================================================
namespace
{
struct PresetDef { const char* name; std::vector<std::pair<const char*, float>> v; };

const std::vector<PresetDef>& presetTable()
{
    static const std::vector<PresetDef> t = {
        { "Init", {} },
        { "Clean Pop",      { {"eq_pres",2}, {"eq_air",3}, {"comp_ratio",3}, {"deess_amt",0.5f}, {"rev_mix",0.15f}, {"dly_mix",0.08f} } },
        { "Dark Trap",      { {"eq_low",3}, {"eq_air",-3}, {"eq_pres",1}, {"comp_ratio",4}, {"drive_db",6}, {"drive_mix",0.25f},
                              {"dbl_mix",0.3f}, {"dly_time",330}, {"dly_mix",0.15f}, {"rev_mix",0.2f} } },
        { "Wide Hyperpop",  { {"eq_air",6}, {"eq_pres",3}, {"drive_db",10}, {"drive_mix",0.4f}, {"dbl_mix",0.6f}, {"cho_mix",0.3f},
                              {"comp_ratio",5}, {"rev_mix",0.25f} } },
        { "Rage Wall",      { {"hpf",120}, {"drive_db",14}, {"drive_mix",0.6f}, {"comp_ratio",6}, {"comp_thresh",-24}, {"deess_amt",0.6f},
                              {"dbl_mix",0.2f}, {"rev_mix",0.1f}, {"out_gain",-2} } },
        { "Ballad Space",   { {"eq_air",2}, {"comp_ratio",2.5f}, {"rev_size",0.8f}, {"rev_mix",0.4f}, {"dly_time",400}, {"dly_fb",0.4f}, {"dly_mix",0.2f} } },
        { "Lo-Fi Tape",     { {"hpf",250}, {"eq_air",-8}, {"eq_pres",-2}, {"drive_db",8}, {"drive_mix",0.5f}, {"cho_mix",0.4f}, {"cho_depth",0.5f}, {"rev_mix",0.1f} } },
        { "Radio Talk",     { {"hpf",120}, {"eq_low",-2}, {"eq_pres",4}, {"comp_ratio",4}, {"deess_amt",0.5f}, {"rev_mix",0.0f} } },
    };
    return t;
}
}

int OpenVoxAudioProcessor::getNumPresets() { return (int) presetTable().size(); }
juce::String OpenVoxAudioProcessor::getPresetName (int i) { return presetTable()[(size_t) i].name; }

void OpenVoxAudioProcessor::setParam (const juce::String& id, float value)
{
    if (auto* p = apvts.getParameter (id))
        p->setValueNotifyingHost (p->convertTo0to1 (value));
}

void OpenVoxAudioProcessor::nudge (const juce::String& id, float delta)
{
    const auto r = apvts.getParameterRange (id);
    setParam (id, juce::jlimit (r.start, r.end, apvts.getRawParameterValue (id)->load() + delta));
}

void OpenVoxAudioProcessor::loadPreset (int index)
{
    if (index < 0 || index >= getNumPresets()) return;
    for (auto* p : getParameters())
        if (auto* r = dynamic_cast<juce::RangedAudioParameter*> (p))
            r->setValueNotifyingHost (r->getDefaultValue());
    for (auto& [id, v] : presetTable()[(size_t) index].v)
        setParam (id, v);
}

// Offline, rule-based "describe the sound" helper. Starts from the current settings.
juce::String OpenVoxAudioProcessor::applyPrompt (const juce::String& text)
{
    const auto t = text.toLowerCase();
    juce::StringArray used;
    auto has = [&] (std::initializer_list<const char*> words, const char* label, auto&& fn)
    {
        for (auto* w : words)
            if (t.contains (w)) { fn(); used.add (label); return; }
    };

    has ({ "dark", "muffled" }, "dark",     [&] { nudge ("eq_air", -4); nudge ("eq_pres", -2); nudge ("eq_low", 2); });
    has ({ "bright", "air", "crisp" }, "bright", [&] { nudge ("eq_air", 4); nudge ("eq_pres", 2); });
    has ({ "warm" }, "warm",                [&] { nudge ("eq_low", 3); nudge ("eq_air", -1); nudge ("drive_mix", 0.15f); });
    has ({ "wide", "stereo", "thick" }, "wide", [&] { nudge ("dbl_mix", 0.4f); nudge ("cho_mix", 0.15f); });
    has ({ "reverb", "space", "wet", "big" }, "reverb", [&] { nudge ("rev_mix", 0.2f); nudge ("rev_size", 0.15f); });
    has ({ "echo", "delay" }, "echo",       [&] { nudge ("dly_mix", 0.2f); });
    has ({ "dirty", "gritty", "distort", "crunch" }, "gritty", [&] { nudge ("drive_db", 8); nudge ("drive_mix", 0.3f); });
    has ({ "tight", "punch" }, "tight",     [&] { nudge ("comp_ratio", 3); nudge ("comp_thresh", -4); nudge ("gate_thresh", 12); });
    has ({ "smooth", "silky" }, "smooth",   [&] { nudge ("deess_amt", 0.2f); nudge ("comp_ratio", 1); });
    has ({ "loud" }, "loud",                [&] { nudge ("comp_makeup", 3); nudge ("out_gain", 2); });
    has ({ "lofi", "lo-fi", "tape" }, "lo-fi", [&] { nudge ("hpf", 150); nudge ("eq_air", -6); nudge ("drive_mix", 0.3f); });
    has ({ "dry", "clean" }, "dry",         [&] { setParam ("rev_mix", 0.f); setParam ("dly_mix", 0.f); setParam ("drive_mix", 0.f); });

    return used.isEmpty() ? "No keywords recognised" : "Applied: " + used.joinIntoString (", ");
}

//==============================================================================
juce::AudioProcessorEditor* OpenVoxAudioProcessor::createEditor() { return new OpenVoxAudioProcessorEditor (*this); }

void OpenVoxAudioProcessor::getStateInformation (juce::MemoryBlock& dest)
{
    if (auto xml = apvts.copyState().createXml()) copyXmlToBinary (*xml, dest);
}

void OpenVoxAudioProcessor::setStateInformation (const void* data, int size)
{
    if (auto xml = getXmlFromBinary (data, size))
        if (xml->hasTagName (apvts.state.getType()))
            apvts.replaceState (juce::ValueTree::fromXml (*xml));
}

juce::AudioProcessor* JUCE_CALLTYPE createPluginFilter() { return new OpenVoxAudioProcessor(); }
