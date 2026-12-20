<!-- SPDX-License-Identifier: GPL-3.0-only -->
<!-- Copyright (C) 2026 MJL -->
<template>
	<NewModal ref="modal" :header="formatMessage(messages.header)" max-width="480px">
		<div class="flex flex-col gap-3">
			<p class="m-0 text-secondary leading-6">
				{{ formatMessage(messages.description) }}
			</p>
			<div class="flex flex-col gap-2">
				<p class="m-0 text-contrast font-semibold">{{ formatMessage(messages.usernameLabel) }}</p>
				<Input
					v-model="username"
					type="text"
					:placeholder="formatMessage(messages.usernamePlaceholder)"
					:maxlength="16"
					wrapper-class="w-full"
					@keydown.enter="submit"
				/>
				<p v-if="errorText" class="m-0 text-sm text-red">{{ errorText }}</p>
			</div>
		</div>
		<template #actions>
			<div class="flex items-center justify-end gap-2">
				<Button type="outlined" @click="modal?.hide()">
					<XIcon />
					{{ formatMessage(commonMessages.cancelButton) }}
				</Button>
				<Button type="colored" color="brand" :disabled="!isValid || submitting" @click="submit">
					<SpinnerIcon v-if="submitting" class="animate-spin" />
					<PlusIcon v-else />
					{{ formatMessage(messages.addButton) }}
				</Button>
			</div>
		</template>
	</NewModal>
</template>

<script setup lang="ts">
import { PlusIcon, SpinnerIcon, XIcon } from '@modrinth/assets'
import { Button, commonMessages, defineMessages, Input, NewModal, useVIntl } from '@modrinth/ui'
import { computed, ref } from 'vue'

import { add_offline_account } from '@/helpers/auth'

const { formatMessage } = useVIntl()

const emit = defineEmits<{
	added: [credentials: { profile: { id: string; name: string } }]
}>()

const modal = ref<InstanceType<typeof NewModal> | null>(null)
const username = ref('')
const submitting = ref(false)
const errorText = ref('')

// Same rule Minecraft uses: 3-16 characters, letters, numbers and underscores.
const isValid = computed(() => /^[A-Za-z0-9_]{3,16}$/.test(username.value))

async function submit() {
	if (!isValid.value || submitting.value) return
	submitting.value = true
	errorText.value = ''
	try {
		const credentials = await add_offline_account(username.value)
		modal.value?.hide()
		emit('added', credentials)
	} catch (error) {
		errorText.value = String(error)
	} finally {
		submitting.value = false
	}
}

function show() {
	username.value = ''
	errorText.value = ''
	modal.value?.show()
}

defineExpose({ show })

const messages = defineMessages({
	header: {
		id: 'minecraft-account.offline.header',
		defaultMessage: 'Add offline account',
	},
	description: {
		id: 'minecraft-account.offline.description',
		defaultMessage:
			'Offline accounts only work in singleplayer, LAN, and on servers running in offline mode (online-mode=false). They cannot join online servers, and skins and capes are not available.',
	},
	usernameLabel: {
		id: 'minecraft-account.offline.username-label',
		defaultMessage: 'Username',
	},
	usernamePlaceholder: {
		id: 'minecraft-account.offline.username-placeholder',
		defaultMessage: 'Enter a username',
	},
	addButton: {
		id: 'minecraft-account.offline.add-button',
		defaultMessage: 'Add account',
	},
})
</script>
