# Telegram Bot

## Overview
A Telegram bot for selling digital products using Telegram Stars as payment. Built with Python and the aiogram library.

## Project Structure
- `main.py` - Main bot application
- `requirements.txt` - Python dependencies

## Setup Requirements
The bot requires a `TELEGRAM_BOT_TOKEN` secret to be configured. Get your bot token from [@BotFather](https://t.me/botfather) on Telegram.

## Running the Bot
The bot runs as a background worker process via the "Telegram Bot" workflow.

## Features
- Product catalog with 16 digital products
- Telegram Stars payment integration
- Automatic product delivery after payment
- Russian language interface

## Recent Changes
- 2026-01-07: Imported project and configured for Replit environment
- Moved bot token to environment variable for security
- Set up console workflow for bot execution
