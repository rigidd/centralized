<script setup lang="ts">
import GuestLayout from "@/Layouts/GuestLayout.vue";
import PrimaryButton from "@/Components/PrimaryButton.vue";
import SecondaryButton from "@/Components/SecondaryButton.vue";
import Spinner from "@/Components/Spinner.vue";
import { Head, usePage } from "@inertiajs/vue3";
import { ClientModel } from "@/models/ClientModel";
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import { User as UserIcon, Mail, Grid, Users } from "lucide-vue-next";

const page = usePage();

const props = defineProps<{
    status?: string;
    client: ClientModel;
    scopes?: { id: string; description: string; }[];
    request?: Record<string, string | number | boolean>;
    authToken: string;
    state: string;
    redirectUri: string;
    nonce?: string;
    alreadyAuthorized?: boolean;
}>();

const loading = ref<boolean>(false);
const autoApproveForm = ref<HTMLFormElement | null>(null);
let autoApproveTimer: ReturnType<typeof setTimeout> | undefined;

onMounted(() => {
    if (props.alreadyAuthorized) {
        autoApproveTimer = setTimeout(() => {
            autoApproveForm.value?.submit();
        }, 2000);
    }
});

onBeforeUnmount(() => {
    if (autoApproveTimer) {
        clearTimeout(autoApproveTimer);
    }
});

const aliasInfo = computed(() => {
    return props.client.redirect_urls?.find((r) => r.url === props.redirectUri);
});

const displayName = computed(() => {
    return aliasInfo.value?.alias || props.client.name;
});

const displayIcon = computed(() => {
    return aliasInfo.value?.icon || props.client.picture;
});

const currentUser = computed(() => {
    return (page.props.auth as any)?.user;
});

/**
 * Map raw scope strings to human-readable labels with icons.
 */
const scopeIcons: Record<string, any> = {
    'openid': UserIcon,
    'profile': UserIcon,
    'email': Mail,
    'groups': Users,
};

const displayScopes = computed(() => {
    if (!props.scopes?.length) return [];

    return props.scopes.map((scope) => ({
        label: scope.description,
        icon: scopeIcons[scope.id] ?? Grid,
    }));
});

const authorizeRoute = computed(() => {
    if (props.nonce)
        return route('passport.authorizations.approve', { nonce: props.nonce })
    return route('passport.authorizations.approve')
})
</script>

<template>
    <GuestLayout>

        <Head :title="`Authorize ${displayName}`" />

        <div v-if="loading" class="flex flex-col items-center gap-5 py-6">
            <Spinner class="dark:text-white" />
            <p class="text-sm text-gray-500 dark:text-gray-400">Redirecting...</p>
        </div>

        <div v-else class="flex flex-col items-center gap-0">

            <!-- App Icon & Name -->
            <div class="flex flex-col items-center gap-2 pb-5">
                <img v-if="displayIcon" :src="displayIcon" :alt="`${displayName} icon`"
                    class="h-16 w-16 rounded-2xl object-contain shadow-sm border border-gray-200 dark:border-gray-600" />
                <div v-else
                    class="h-16 w-16 rounded-2xl bg-gray-200 dark:bg-gray-700 flex items-center justify-center text-xl font-bold text-gray-500 dark:text-gray-300">
                    {{ displayName.charAt(0).toUpperCase() }}
                </div>

                <div class="text-center">
                    <h1 class="text-lg font-bold text-gray-900 dark:text-gray-100">{{ displayName }}</h1>
                    <p v-if="displayName !== client.name" class="text-xs text-gray-500 dark:text-gray-400">{{
                        client.name }}</p>
                </div>
            </div>

            <div class="w-full border-t border-gray-200 dark:border-gray-700" />

            <!-- Wants access -->
            <div class="w-full py-4">
                <p class="text-center text-sm text-gray-500 dark:text-gray-400 mb-4">
                    Wants access to your Centralized account
                </p>

                <!-- Scopes list -->
                <ul v-if="displayScopes.length" class="space-y-3">
                    <li v-for="scope in displayScopes" :key="scope.label"
                        class="flex items-center gap-3 text-sm text-gray-700 dark:text-gray-300">
                        <component :is="scope.icon" class="h-4 w-4 shrink-0 text-gray-400 dark:text-gray-500" />
                        {{ scope.label }}
                    </li>
                </ul>
            </div>

            <div class="w-full border-t border-gray-200 dark:border-gray-700" />

            <!-- Signed-in user identity chip -->
            <div class="py-4 flex justify-center w-full">
                <div v-if="currentUser"
                    class="inline-flex items-center gap-2 rounded-full bg-gray-100 dark:bg-gray-700 px-3 py-1.5 text-xs text-gray-600 dark:text-gray-300">
                    <span
                        class="h-5 w-5 rounded-full bg-gray-300 dark:bg-gray-600 flex items-center justify-center text-[10px] font-bold text-gray-700 dark:text-gray-200 uppercase">
                        {{ currentUser.name?.charAt(0) }}
                    </span>
                    {{ currentUser.email }}
                </div>
            </div>

            <!-- Already authorized animation & auto-approve -->
            <div v-if="alreadyAuthorized" class="flex w-full flex-col items-center justify-center py-2">
                <div class="success-animation">
                    <svg class="checkmark" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 52 52" aria-label="Authorized">
                        <circle class="checkmark__circle" cx="26" cy="26" r="25" fill="none" />
                        <path class="checkmark__check" fill="none" d="M14.1 27.2l7.1 7.2 16.7-16.8" />
                    </svg>
                </div>

                <form ref="autoApproveForm" method="POST" :action="authorizeRoute" class="hidden">
                    <input type="hidden" name="_token" :value="page.props.auth.csrf_token" autocomplete="off" />
                    <input type="hidden" name="state" :value="state" />
                    <input type="hidden" name="client_id" :value="client.id" />
                    <input type="hidden" name="auth_token" :value="authToken" />
                </form>
            </div>

            <!-- Action buttons -->
            <div v-else class="flex w-full items-center justify-between gap-3">
                <form method="POST" :action="route('passport.authorizations.deny')" class="flex-1">
                    <input type="hidden" name="_token" :value="page.props.auth.csrf_token" autocomplete="off" />
                    <input type="hidden" name="_method" value="DELETE" />
                    <input type="hidden" name="state" :value="state" />
                    <input type="hidden" name="client_id" :value="client.id" />
                    <input type="hidden" name="auth_token" :value="authToken" />
                    <SecondaryButton type="submit" class="w-full justify-center">
                        Cancel
                    </SecondaryButton>
                </form>

                <form method="POST" :action="authorizeRoute" class="flex-1">
                    <input type="hidden" name="_token" :value="page.props.auth.csrf_token" autocomplete="off" />
                    <input type="hidden" name="state" :value="state" />
                    <input type="hidden" name="client_id" :value="client.id" />
                    <input type="hidden" name="auth_token" :value="authToken" />
                    <PrimaryButton type="submit" class="w-full justify-center">
                        Authorize
                    </PrimaryButton>
                </form>
            </div>
        </div>
    </GuestLayout>
</template>

<style scoped>
.success-animation {
    display: flex;
    align-items: center;
    justify-content: center;
}

.checkmark {
    width: 56px;
    height: 56px;
    border-radius: 50%;
    display: block;
    stroke-width: 2;
    stroke: #4bb71c;
    stroke-miterlimit: 10;
    box-shadow: inset 0px 0px 0px #4bb71c;
    animation: fill 0.4s ease-in-out 0.4s forwards, scale 0.3s ease-in-out 0.9s both;
}

.checkmark__circle {
    stroke-dasharray: 166;
    stroke-dashoffset: 166;
    stroke-width: 2;
    stroke-miterlimit: 10;
    stroke: #4bb71c;
    fill: none;
    animation: stroke 0.6s cubic-bezier(0.65, 0, 0.45, 1) forwards;
}

.checkmark__check {
    transform-origin: 50% 50%;
    stroke-dasharray: 48;
    stroke-dashoffset: 48;
    stroke: #ffffff;
    stroke-width: 3;
    animation: stroke 0.3s cubic-bezier(0.65, 0, 0.45, 1) 0.6s forwards;
}

@keyframes stroke {
    100% {
        stroke-dashoffset: 0;
    }
}

@keyframes scale {
    0%, 100% {
        transform: none;
    }
    50% {
        transform: scale3d(1.1, 1.1, 1);
    }
}

@keyframes fill {
    100% {
        box-shadow: inset 0px 0px 0px 30px #4bb71c;
    }
}
</style>
